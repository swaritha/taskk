# Secure Vault System with Off-Chain Authorization

This project implements a secure, decentralized vault system that separates asset custody from permission validation. It allows users to withdraw funds only when they provide a valid cryptographic signature generated off-chain by an administrator.

## 🏗 System Architecture

The system follows a **Separation of Concerns** pattern consisting of two smart contracts:

1.  **SecureVault (`SecureVault.sol`)**:
    * **Responsibility**: Holds ETH and executes transfers.
    * **Security**: It does *not* perform signature verification. It relies entirely on the `AuthorizationManager` to validate permissions.
    * **Context Binding**: Passes its own address (`address(this)`) to the manager to ensure signatures are bound to this specific vault instance.

2.  **AuthorizationManager (`AuthorizationManager.sol`)**:
    * **Responsibility**: Verifies cryptographic signatures and enforces replay protection.
    * **Security**: Uses ECDSA to recover the signer's address.
    * **Replay Protection**: Maintains a `processedAuths` mapping to ensure every unique authorization ID (nonce) can be used exactly once.
## 📊 System Architecture

```mermaid
graph TD
    User[User / Recipient]
    Admin[Off-Chain Admin]
    
    subgraph "On-Chain System"
        Vault[SecureVault Contract]
        Auth[AuthorizationManager Contract]
    end

    Admin -- "1. Signs Message (Off-Chain)" --> User
    User -- "2. Calls withdraw()" --> Vault
    Vault -- "3. Calls verifyAuthorization()" --> Auth
    Auth -- "4. Returns True/False" --> Vault
    Vault -- "5. Transfers ETH" --> User

    style Vault fill:#f9f,stroke:#333,stroke-width:2px
    style Auth fill:#bbf,stroke:#333,stroke-width:2px
```

## 🔄 Interaction Flow

```mermaid
sequenceDiagram
    participant Admin as Off-Chain Admin
    participant User as User
    participant Vault as SecureVault
    participant Auth as AuthManager

    Note over Admin, User: Step 1: Authorization
    Admin->>User: Generates Signature (Vault + Recipient + Amt + Nonce)

    Note over User, Vault: Step 2: Execution
    User->>Vault: withdraw(recipient, amount, nonce, signature)
    
    Vault->>Auth: verifyAuthorization(vaultAddress, recipient, amount, nonce, signature)
    
    alt Signature Valid & Nonce Unused
        Auth->>Auth: Mark Nonce as Used (Replay Protection)
        Auth-->>Vault: Return True
        Vault->>Vault: Check Balance
        Vault->>User: Transfer ETH
        Vault->>Vault: Emit Withdrawal Event
    else Signature Invalid OR Replay Detected
        Auth-->>Vault: Return False / Revert
        Vault-->>User: Revert Transaction
    end
```

## 🔒 Security Design

### Authorization Flow
1.  **Off-Chain**: An administrator signs a message containing `(vaultAddress, recipient, amount, authId)`.
2.  **On-Chain**: The user submits this signature to the Vault.
3.  **Verification**: The Vault calls the Manager. The Manager reconstructs the message hash and recovers the signer.
4.  **Execution**: If the signer matches the Admin and the `authId` is unused, the Vault releases funds.

### Replay Protection
To prevent a user from using a valid signature multiple times, the `AuthorizationManager` tracks the `authId` (nonce).
* **Mechanism**: `mapping(bytes32 => bool) public processedAuths;`
* **Enforcement**: `require(!processedAuths[authId], "Authorization already used");`
* **State Update**: The ID is marked as `true` *before* the transaction completes.

## 🚀 How to Run (Docker)

The entire environment is containerized. You do not need Node.js or Hardhat installed on your host machine.

### 1. Start the System
This command will start a local blockchain, compile contracts, and deploy them automatically.

```bash
docker-compose up --build