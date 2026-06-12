# Research: sources/linux/arch/arm64/crypto/sm4-ce-cipher-glue.c

## Purpose
This file registers a simple `crypto_alg` implementation for single-block SM4 using the arm64 Crypto Extension backend. It bridges generic `sm4_expandkey` state with the one-block assembly helper and falls back to the software block cipher when SIMD is unavailable.

## Important APIs/Data Structures
- Uses the standard `struct sm4_ctx` as the algorithm context.
- `sm4_ce_setkey` delegates to the generic `sm4_expandkey`.
- `sm4_ce_encrypt` and `sm4_ce_decrypt` decide between `sm4_crypt_block` and the assembly routine `sm4_ce_do_crypt` based on `crypto_simd_usable()`.
- `sm4_ce_alg` is a `struct crypto_alg` with `CRYPTO_ALG_TYPE_CIPHER`.

## Control Flow
- Key setup is entirely generic and produces both encryption and decryption round-key arrays in `struct sm4_ctx`.
- Encrypt/decrypt first check whether the current context may use SIMD; if not, they call the generic software implementation directly.
- Otherwise they enter `scoped_ksimd()` and dispatch one block to `sm4_ce_do_crypt`.
- Module init and exit register and unregister the single cipher algorithm.

## Dependencies
- Uses `asm/neon.h`, `asm/simd.h`, `crypto/internal/simd.h`, and the generic SM4 implementation from `crypto/sm4.h`.
- Consumes the assembly symbol in `sm4-ce-cipher-core.S`.

## Integration Points
- Registers the plain `sm4` cipher with driver name `sm4-ce`.
- Complements the richer skcipher/aead SM4 CE modules but is independent from them.
- The fallback to software keeps the algorithm usable in contexts where kernel SIMD is temporarily unavailable.

## Risks
- The algorithm name `sm4` competes with other implementations; priority and feature registration order determine which backend users get.
- The block interface is simpler than skcipher, but misuse of SIMD gating would still risk kernel state corruption.
- Key setup relies on the generic expander, so any change in `struct sm4_ctx` layout must remain compatible with the assembly helper.

## Test/Build Signals
- `module_cpu_feature_match(SM4, sm4_ce_mod_init)` gates registration on SM4 hardware support.
- The explicit software fallback makes correctness less sensitive to preemption context, but performance testing must cover both branches.
- Standard SM4 cipher self-tests exercise this module once registered.
