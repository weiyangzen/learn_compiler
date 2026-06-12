# Research: sources/linux/include/uapi/linux/keyctl.h

## Purpose
`keyctl.h` defines command numbers, special keyring IDs, default request-key targets, and argument structures for the Linux key management `keyctl()` syscall.

## Important APIs/Data Structures
Special keyring IDs include thread, process, session, user, user-session, group, request-key auth, and requestor keyrings. `KEYCTL_*` command numbers cover keyring lookup/join, update, revoke, chown, permissions, describe, clear/link/unlink/search/read, instantiate/negate/reject, timeout, authority, security labels, persistent keyrings, Diffie-Hellman, public-key query/encrypt/decrypt/sign/verify, keyring restrictions, move, capabilities, and watch support. Structures include `keyctl_dh_params`, `keyctl_kdf_params`, `keyctl_pkey_query`, and `keyctl_pkey_params`.

## Control Flow
User space calls `keyctl()` with a command number and command-specific arguments. Keyring operations manipulate links and permissions; request-key operations instantiate or reject pending keys; crypto operations use key IDs and parameter structures; capability queries return feature bits indicating supported operations.

## Dependencies
The header includes `<linux/types.h>` for fixed-width and key serial types.

## Integration Points
It integrates with the Linux key retention service, request-key upcalls, encrypted or trusted key users, public-key crypto providers, persistent per-user keyrings, LSM security labels, and watch queues.

## Risks
Many commands are permission-sensitive and interact with key possession, link permissions, and namespaces. Special negative key IDs are not errors. Crypto parameter buffers require exact sizing, and capabilities should be queried before assuming public-key or Diffie-Hellman support.

## Test/Build Signals
Build tests should compile syscall wrappers for each structure. Runtime tests should create a session keyring, add/search/read/update/revoke test keys, query capabilities, and verify permission failures for unauthorized key access.
