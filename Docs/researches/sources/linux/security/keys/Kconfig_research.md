# Research: sources/linux/security/keys/Kconfig
## Purpose
This Kconfig file defines kernel key retention support and optional key types/features in the listed keys subset.

## Important APIs/Data Structures
- `KEYS` enables the core key retention service and keyrings.
- `KEYS_REQUEST_CACHE`, `PERSISTENT_KEYRINGS`, `BIG_KEYS`, `TRUSTED_KEYS`, `ENCRYPTED_KEYS`, `USER_DECRYPTED_DATA`, `KEY_DH_OPERATIONS`, and `KEY_NOTIFICATIONS` configure optional features.
- Trusted-key configuration is delegated to `security/keys/trusted-keys/Kconfig`.

## Control Flow
Kconfig symbols select crypto libraries and determine which source files the keys Makefile builds. `KEY_DH_OPERATIONS`, `BIG_KEYS`, and `ENCRYPTED_KEYS` directly control files in this work item.

## Dependencies
The options depend on or select tmpfs, crypto, trusted keys, watch queues, persistent keyring support, and other kernel facilities.

## Integration Points
The Makefile uses these symbols to include `big_key.o`, `dh.o`, encrypted keys, compat DH support, and key notifications. Other security subsystems such as integrity use keyrings and key types exposed by this configuration.

## Risks
Feature combinations affect syscall availability and key type registration. Enabling encrypted/trusted/big keys selects crypto code with security-sensitive storage semantics. Disabling `KEYS` removes all dependent functionality.

## Test/Build Signals
Build coverage should include `KEYS=n`, core keys only, big keys, encrypted keys, trusted keys, DH operations, compat builds, and key notifications. Runtime signals include keyctl feature availability and key type registration.
