# Research: sources/linux/crypto/sha1.c

## Purpose
Provides Crypto API wrappers for SHA-1 and HMAC-SHA1 using the shared SHA-1 library implementation. Like the MD5 wrapper, its main job is adapting library contexts to the shash import/export ABI and registering the plain and HMAC algorithm variants.

## Important APIs/data structures
The file uses `struct sha1_ctx` from `<crypto/sha1.h>` and defines `SHA1_SHASH_STATE_SIZE` plus layout `static_assert()` checks to pin the serialization contract. `__crypto_sha1_export()` and `__crypto_sha1_import()` normalize the bytecount and preserve the buffered partial-block length in an extra trailer byte. The `crypto_sha1_*` and `crypto_hmac_sha1_*` callbacks forward to the shared library routines.

## Control flow
Most digest operations are pass-through wrappers over the SHA-1 library. Export/import provide the additional state-marshalling logic needed by the shash API. Module init registers raw SHA-1, library SHA-1, HMAC-SHA1, and library HMAC-SHA1 aliases; module exit unregisters them as a batch.

## Dependencies
Depends on the shared SHA-1 library, the internal hash registration API, and exported zero-message hash constants. It does not implement the SHA-1 compression schedule locally.

## Integration points
This file connects the generic SHA-1 library code to Crypto API users and to higher-level keyed hash users through the HMAC registrations. It also participates in compatibility with legacy shash state formats by carefully preserving serialization layout expectations.

## Risks
SHA-1 is still widely present for compatibility but is cryptographically weak for collision resistance. Implementation risk is concentrated in the state export/import compatibility layer rather than the compression logic itself. Alias management and priority interactions matter because several names map to essentially the same underlying implementation.

## Test/build signals
Build-time assurance comes from the layout assertions. Runtime validation includes correct SHA-1 and HMAC-SHA1 digests, correct zero-message hashes, and successful export/import of partially processed states without digest drift.
