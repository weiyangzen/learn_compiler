# Research: sources/linux/arch/x86/crypto/blowfish_glue.c

## Purpose
This file registers the x86-optimized Blowfish implementation with the Linux crypto API. It bridges generic Blowfish key setup and skcipher walking with the scalar and 4-way assembly routines.

## Important APIs/Data Structures
- Assembly dependencies: `blowfish_enc_blk`, `blowfish_dec_blk`, `blowfish_enc_blk_4way`, `__blowfish_dec_blk_4way`.
- Registered algorithms:
  - `blowfish` as a single-block `crypto_alg`.
  - `ecb(blowfish)` and `cbc(blowfish)` as `skcipher_alg` instances.
- Small inline wrappers split `__blowfish_dec_blk_4way` into ECB and CBC specializations by fixing the `cbc` boolean.

## Control Flow
- Single-block cipher operations call the scalar assembly routines directly.
- ECB walk prefers 4-block encryption/decryption and falls back to scalar for the tail.
- CBC encryption stays scalar because the chain dependency prevents easy parallel encryption in this file.
- CBC decryption uses the 4-way assembly routine when possible and scalar fallback otherwise.
- Module init optionally rejects Pentium 4 systems via `is_blacklisted_cpu()` unless `force=1` is supplied.

## Dependencies
- Includes `crypto/blowfish.h`, `crypto/internal/skcipher.h`, and `ecb_cbc_helpers.h`.
- Uses generic `blowfish_setkey` for both cipher and skcipher registrations.
- Depends on x86 CPU vendor/model information for the blacklist check.

## Integration Points
- Registers and unregisters through `crypto_register_alg`, `crypto_register_skciphers`, and the matching unregister functions.
- Uses `struct bf_ctx` from the generic Blowfish implementation while delegating block processing to assembly.
- Mode-walk helper macros hide the scatterwalk details and define the contract for chunk sizes.

## Risks
- The CPU blacklist is performance-motivated, not correctness-motivated; removing it would not obviously fail tests but could create regressions on old hardware.
- CBC decrypt relies on the assembly routine's expectation of contiguous source blocks for XOR chaining.
- The mix of cipher API and skcipher API registrations means context and key-setup assumptions must stay aligned across both interfaces.

## Test/Build Signals
- The module exposes aliases `blowfish` and `blowfish-asm`, showing it is intended as a drop-in accelerated implementation.
- Priorities `200` and `300` indicate intended ordering versus generic implementations.
- Successful registration requires both the single-block and skcipher assembly symbols to link, so build failures catch partial object omission.
