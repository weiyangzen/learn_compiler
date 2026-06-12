# Research: sources/linux/security/integrity/evm/evm_secfs.c

## Purpose
This file exposes EVM runtime controls under securityfs, including key/setup signaling and optional runtime protected-xattr list extension.

## Important APIs/data structures
- `evm_read_key()` reports initialized flags excluding `EVM_SETUP_COMPLETE`.
- `evm_write_key()` accepts privileged initialization flags and optionally loads the encrypted HMAC key.
- Optional `evm_read_xattrs()` and `evm_write_xattrs()` expose `evm_xattrs` when `CONFIG_EVM_ADD_XATTRS` is enabled.
- `evm_init_secfs()` creates `/sys/kernel/security/integrity/evm/evm`, a top-level symlink, and optional `evm_xattrs`.

## Control flow
Initialization ensures the shared integrity directory exists, creates the EVM directory, control file, symlink, and optional xattr file. Writing to `evm` is allowed only for `CAP_SYS_ADMIN` before setup completion, validates requested flag bits, prevents metadata-write enablement after HMAC load, loads the HMAC key for `EVM_INIT_HMAC`, and marks setup complete. Optional xattr writes either lock the list by writing "." or append/enable a `security.*` xattr under a mutex.

## Dependencies
The file depends on securityfs, capability checks, audit logging, user-copy helpers, EVM global state, encrypted key loading through `evm_init_key()`, and the protected xattr list.

## Integration points
Userspace uses these securityfs files to complete EVM setup after loading keys. `evm_main.c` and `evm_crypto.c` consume the resulting `evm_initialized` flags and xattr list.

## Risks
The `evm` control is intentionally one-way once setup is complete. Runtime xattr additions are append-only and traversed locklessly by hot paths, so deletion is not supported. Misconfigured initialization flags can leave EVM in metadata-write mode or without future HMAC capability.

## Test/build signals
Runtime signals include readable `evm` state, successful writes by privileged users, expected `-EPERM` after setup completion, and audit records for `evm_xattrs` writes. Build should include optional xattr controls only with `CONFIG_EVM_ADD_XATTRS`.
