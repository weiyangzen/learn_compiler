# Research: sources/linux/crypto/md5.c

## Purpose
Provides Crypto API wrappers for MD5 and HMAC-MD5 on top of the shared MD5 library code. It focuses on adapting the library context layout to the shash import/export ABI, wiring zero-message digest constants, and registering both plain and HMAC variants.

## Important APIs/data structures
The file relies on `struct md5_ctx` from `<crypto/md5.h>` and defines `MD5_SHASH_STATE_SIZE` to match the shash serialization format. `__crypto_md5_export()` and `__crypto_md5_import()` normalize the byte count so partially filled blocks can round-trip through shash state save/restore, while `crypto_md5_*` and `crypto_hmac_md5_*` callbacks forward to the underlying library helpers.

## Control flow
Initialization and update/final requests are mostly thin pass-throughs into the MD5 and HMAC-MD5 library functions. The extra logic sits in state management: export strips the bytecount down to a block-aligned value and stores the partial-byte count in an extra trailer byte, while import restores it. Module init registers four algorithm identities spanning raw MD5, library MD5, HMAC-MD5, and library HMAC-MD5 aliases.

## Dependencies
Depends on the shared MD5 implementation in the crypto library, the internal shash registration API, and the zero-message hash constants exported for fast-path users. The file does not implement the compression function itself; it is purely an adapter and registration layer.

## Integration points
This is the bridge between the generic MD5 library code and Crypto API consumers that expect `shash` algorithms with import/export support. HMAC users also enter through this file because it wires the setkey/init/update/final hooks for keyed MD5 contexts.

## Risks
Most risk lies in state serialization compatibility: the layout assertions and trailer-byte scheme must remain synchronized with legacy consumers and the underlying context definition. MD5 itself is cryptographically weak, so policy-sensitive subsystems should not treat availability here as endorsement. Alias proliferation also increases the chance of subtle driver-name or priority conflicts if another provider registers overlapping names.

## Test/build signals
Build-time checks include the `static_assert()` layout guarantees. Runtime signals are successful registration of all aliases, correct plain and HMAC digests, and successful export/import round trips across states with partial blocks buffered.
