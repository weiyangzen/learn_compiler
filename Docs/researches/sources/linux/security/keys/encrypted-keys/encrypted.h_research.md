# Research: sources/linux/security/keys/encrypted-keys/encrypted.h

## Purpose

This header provides the small local interface used by the encrypted-key implementation. It conditionally exposes trusted-key master lookup support and defines encrypted-key debugging helpers that can dump master, plaintext, ciphertext, and HMAC material when `ENCRYPTED_DEBUG` is enabled.

## Important APIs/Data Structures

- `request_trusted_key()` is declared when trusted keys are built in or when trusted/encrypted key modules can cooperate; otherwise an inline stub returns `-EOPNOTSUPP`.
- `dump_master_key()`, `dump_decrypted_data()`, `dump_encrypted_data()`, and `dump_hmac()` are inline debug hooks.
- The debug helpers operate on `struct encrypted_key_payload`, whose concrete layout comes from the public encrypted key type header included by the C file, not from this local header.

## Control Flow

The header has no runtime control flow in normal builds. Compile-time configuration selects either the real `request_trusted_key()` declaration or a fallback stub. `ENCRYPTED_DEBUG` selects between `print_hex_dump()`/`pr_info()` implementations and empty inline functions.

## Dependencies

The trusted-key declaration depends on `CONFIG_TRUSTED_KEYS` or the trusted/encrypted module combination. The debug helpers depend on kernel logging APIs and the encrypted-key payload fields used by `encrypted.c`.

## Integration Points

`encrypted.c` includes this header to call `request_trusted_key()` without hard-requiring trusted-key support. `masterkey_trusted.c` supplies the real implementation when trusted keys are available. The debug helpers are called around master-key acquisition, encryption, decryption, and HMAC operations.

## Risks

Enabling `ENCRYPTED_DEBUG` prints highly sensitive key material to kernel logs, so it must remain disabled for production builds. The trusted-key stub must return an error pointer consistently because `encrypted.c` treats master-key acquisition through the normal `IS_ERR()` path. Configuration mistakes around module combinations would show up as missing trusted-key support rather than a partial implementation.

## Test/Build Signals

Build signals are configuration dependent: encrypted keys should compile both with and without trusted-key support. With `ENCRYPTED_DEBUG=0`, the dump helpers should optimize away. With trusted keys disabled, attempts to use a `trusted:` master should return the unsupported/not-found path from `encrypted.c`.
