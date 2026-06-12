# Research: sources/linux/arch/arm64/crypto/sm4-neon-glue.c

## Purpose
This file registers the NEON-based SM4 implementation as Linux skcipher algorithms for systems that have SIMD but not necessarily the dedicated SM4 instructions. It provides ECB, CBC, and CTR wrappers around the assembly backend and generic software fallbacks where needed.

## Important APIs/Data Structures
- Uses the generic `struct sm4_ctx` context and the generic `sm4_expandkey`.
- Declares assembly entry points `sm4_neon_crypt`, `sm4_neon_cbc_dec`, and `sm4_neon_ctr_crypt`.
- Request handlers are `sm4_ecb_do_crypt`, `sm4_cbc_encrypt`, `sm4_cbc_decrypt`, and `sm4_ctr_crypt`.
- `sm4_algs` registers three `skcipher_alg` instances with driver names ending in `-neon`.

## Control Flow
- `sm4_setkey` is entirely generic and fills encrypt/decrypt round-key arrays in the context.
- ECB processing walks the request and dispatches full blocks to `sm4_neon_crypt`.
- CBC encrypt is implemented in C by XORing with the IV and calling `sm4_crypt_block` block-by-block; CBC decrypt uses the NEON assembly bulk backend.
- CTR processing uses the NEON backend for full blocks and falls back to `sm4_crypt_block` plus `crypto_inc` for the final short tail.
- Module init registers all three algorithms and exit unregisters them.

## Dependencies
- Uses `asm/neon.h`, `asm/simd.h`, internal SIMD/skcipher helpers, and generic SM4 software routines.
- Consumes the assembly helpers from `sm4-neon-core.S`.

## Integration Points
- Registers `ecb(sm4)`, `cbc(sm4)`, and `ctr(sm4)` with lower priority than the SM4 Crypto Extension backend.
- Works as the architecture-specific mid-tier between the generic software implementation and the fully accelerated SM4 CE implementation.

## Risks
- Mixed implementation strategy means CBC encrypt and CTR tails use software while bulk decrypt/encrypt use NEON; differences in endian or IV semantics would show up as interoperability bugs.
- The module does not explicitly gate on `ASIMD`; it relies on being built/run in an arm64 environment where NEON SIMD helpers and crypto framework expectations hold.
- Tail handling in CTR must preserve in-place semantics while mutating the caller IV.

## Test/Build Signals
- Successful registration of three skcipher algorithms is the primary module-level build signal.
- Runtime correctness is covered by standard SM4 skcipher self-tests, especially cases with short final CTR fragments.
- On systems with both NEON and SM4 instructions, priority ordering determines whether this backend is used.
