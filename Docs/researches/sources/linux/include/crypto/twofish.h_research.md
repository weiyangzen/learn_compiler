# Research: sources/linux/include/crypto/twofish.h

## Purpose
This header defines Twofish block cipher constants, context storage, and key setup entry points.

## Important APIs and Data Structures
Constants define minimum and maximum key sizes and 16-byte block size. `struct twofish_ctx` stores key-dependent S-boxes and subkeys. APIs include `__twofish_setkey()` for direct context setup and `twofish_setkey()` for crypto transform integration.

## Control Flow
Twofish providers expand caller key material into the context, then encryption/decryption implementation files use the populated context to process blocks.

## Dependencies
The header depends on Linux integer types and forward declares `struct crypto_tfm`.

## Integration Points
Twofish skcipher modes and accelerated variants use the common context and setkey helpers.

## Risks
Key length must be between 16 and 32 bytes and accepted lengths must match Twofish rules. Context layout must stay compatible with implementation code.

## Test and Build Signals
Signals include Twofish known-answer tests, setkey length validation, mode-level encrypt/decrypt tests, and generic versus accelerated equivalence where present.
