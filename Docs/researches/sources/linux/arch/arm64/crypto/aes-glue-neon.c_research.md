# Research: sources/linux/arch/arm64/crypto/aes-glue-neon.c

## Purpose
This file instantiates the shared AES skcipher glue for the NEON backend.

## Important APIs/data structures
Its only mechanism is including `aes-glue.c` without defining `USE_V8_CRYPTO_EXTENSIONS`. That selects the NEON-specific `neon_aes_*` function bindings, the lower priority value, and the `"neon"` driver-name suffixes.

## Control flow
There is no independent logic here; all runtime behavior comes from the included `aes-glue.c` specialized for the non-Crypto-Extensions path.

## Dependencies
It depends on `aes-glue.c` remaining parameterized by the `USE_V8_CRYPTO_EXTENSIONS` macro and on NEON AES helper symbols being available.

## Integration points
The file is built into `aes-neon-blk.o` and provides the fallback accelerated skcipher implementation when Crypto Extensions are not used.

## Risks
As with the CE wrapper, the risk lies in the include-template pattern. Shared-file edits can accidentally favor one backend and break the other if the macro split is not preserved carefully.

## Test/build signals
Signals are successful compilation of `aes-neon-blk.o` and registration of `*-aes-neon` algorithms when the module is enabled.
