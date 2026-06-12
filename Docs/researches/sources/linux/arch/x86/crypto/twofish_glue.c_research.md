# Research: sources/linux/arch/x86/crypto/twofish_glue.c

## Purpose
This file registers the classic single-block assembly-backed Twofish cipher as a `crypto_alg` cipher implementation rather than a skcipher mode wrapper.

## Important APIs and Data Structures
- Exported assembly symbols: `twofish_enc_blk` and `twofish_dec_blk`.
- `twofish_encrypt()` and `twofish_decrypt()` are thin adapters around those assembly routines.
- `struct crypto_alg alg` registers the raw `"twofish"` cipher with driver name `"twofish-asm"` and priority 200.

## Control Flow
- Module init calls `crypto_register_alg(&alg)`.
- Encrypt/decrypt operations invoked through the crypto API dispatch directly into the assembly block routines using the transform context.
- Module exit unregisters the algorithm.

## Dependencies
- Generic key setup `twofish_setkey` from `crypto/twofish.h`.
- Assembly block routines from the x86-specific implementation.
- Legacy cipher API (`CRYPTO_ALG_TYPE_CIPHER`), not the skcipher mode interface.

## Integration Points
- Provides the base assembly cipher implementation that higher-level skcipher wrappers conceptually build on.
- Exported scalar block routines are reused by other Twofish glue modules in this subset.

## Risks
- This older-style cipher registration differs from the skcipher wrappers, so behavior and API expectations are not identical.
- Any issue in the assembly block routines affects both this registration and all other Twofish wrappers.

## Test/Build Signals
- Build requires linkage of `twofish_setkey` and the assembly symbols.
- Functional tests should include raw cipher known-answer tests and confirmation that the module registers under `"twofish-asm"`.
