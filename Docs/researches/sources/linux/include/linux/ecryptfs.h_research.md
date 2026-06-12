# Research: sources/linux/include/linux/ecryptfs.h

## Purpose
This header defines eCryptfs versioning constants, cipher identifiers, key/token sizes, and authentication token structures shared with eCryptfs users.

## Important APIs/data structures
- Version and feature flags describe supported file format and capabilities such as passphrase, pubkey, plaintext passthrough, policy, xattr, multikey, HMAC, filename encryption, and GCM.
- Size constants define password, salt, signature, key, encrypted-key, and PKI-name lengths.
- RFC2440 cipher constants identify symmetric and RSA cipher algorithms.
- `struct ecryptfs_session_key`, `struct ecryptfs_password`, `struct ecryptfs_private_key`, and `struct ecryptfs_auth_tok` model session keys and authentication tokens.
- `enum ecryptfs_token_types` distinguishes password and private-key tokens; token flags describe encryption/decryption state and persistence.

## Control flow
Userspace or kernel eCryptfs code fills authentication tokens with passphrase/private-key material, salts, signatures, and session key state. eCryptfs then uses version flags and cipher IDs to interpret file headers or key payloads.

## Dependencies
The header is mostly self-contained and uses fixed-width integer types from included kernel/UAPI context.

## Integration points
It connects eCryptfs kernel code, key management, mount/authentication tooling, and encrypted file metadata formats.

## Risks
The structures contain security-sensitive material and fixed-size buffers. Incorrect size handling can truncate keys or signatures. Feature and cipher constants are file-format ABI; changing them breaks compatibility with existing encrypted data.

## Test/build signals
Build coverage comes from eCryptfs and key/token consumers. Runtime signals include successful mount authentication, file header parsing, session key decrypt/encrypt state transitions, and compatibility with supported eCryptfs file versions.
