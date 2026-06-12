# Research: sources/linux/fs/ecryptfs/debug.c

## Purpose

`debug.c` contains diagnostic helpers for printing eCryptfs authentication-token and byte-buffer contents. It is intentionally support code: it does not mutate crypto state, mount state, or filesystem objects, but it can expose sensitive values when verbosity is enabled.

## Important APIs/Data Structures

- `ecryptfs_dump_auth_tok(struct ecryptfs_auth_tok *auth_tok)` prints authentication-token type, passphrase salt/signature, session-key flags, and encrypted/decrypted key lengths.
- `ecryptfs_dump_hex(char *data, int bytes)` wraps `print_hex_dump()` for raw byte dumps.
- The routines understand `struct ecryptfs_auth_tok`, including password/private-key token type flags and `struct ecryptfs_session_key` flags.
- They use `ecryptfs_to_hex()` from `ecryptfs_kernel.h` and the global `ecryptfs_verbosity`.

## Control Flow

`ecryptfs_dump_auth_tok()` starts by identifying whether the token is private-key or passphrase based. For passphrase tokens it prints salt and signature, then inspects session-key flags to describe whether userspace should decrypt/encrypt and whether decrypted or encrypted key material is present. Actual key bytes are dumped only when `ecryptfs_verbosity > 0`.

`ecryptfs_dump_hex()` immediately returns unless verbosity is at least 1. When enabled, it emits a standard offset-prefixed hex dump with an `ecryptfs:` prefix.

## Dependencies

The file depends on kernel string helpers, `print_hex_dump()`, eCryptfs auth-token constants from `<linux/ecryptfs.h>` through `ecryptfs_kernel.h`, and `__ecryptfs_printk()` implemented in `main.c`.

## Integration Points

`crypto.c` and `keystore.c` call these helpers while tracing IV derivation, key generation, FEK decryption, packet parsing, and auth-token selection. The functions are globally declared in `ecryptfs_kernel.h`, so any eCryptfs source can use them.

## Risks

The main risk is leakage of secret key material to the kernel log when verbosity is enabled. The code prints decrypted and encrypted session keys and auth-token internals during sensitive cryptographic flows. Another risk is that diagnostic output could be used in hot paths if verbosity is enabled, making crypto and metadata operations slower and noisier.

## Test/Build Signals

Build signals are simple: references to `ecryptfs_dump_auth_tok()` and `ecryptfs_dump_hex()` should resolve, and format-string compilation should remain clean. Runtime validation is usually manual: set `ecryptfs_verbosity=0` and confirm no hex dumps, then set it above zero in a controlled test environment and confirm expected debug lines appear without crashing on password or private-key auth tokens.
