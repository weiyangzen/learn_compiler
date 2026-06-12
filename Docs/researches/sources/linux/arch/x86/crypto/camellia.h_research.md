# Research: sources/linux/arch/x86/crypto/camellia.h

## Purpose
This header defines the Camellia x86 acceleration contract shared by the C glue layers and the assembly backends. It packages the x86-specific context shape, width constants, and function prototypes needed across scalar, 2-way, and AES-NI vector implementations.

## Important APIs/Data Structures
- Constants: `CAMELLIA_MIN_KEY_SIZE`, `CAMELLIA_MAX_KEY_SIZE`, `CAMELLIA_BLOCK_SIZE`, `CAMELLIA_TABLE_BYTE_LEN`, and `CAMELLIA_PARALLEL_BLOCKS`.
- `struct camellia_ctx` contains the precomputed `key_table` and a `key_length` selector.
- Key setup API: `__camellia_setkey`.
- Block APIs:
  - Scalar: `__camellia_enc_blk`, `camellia_dec_blk`.
  - 2-way: `__camellia_enc_blk_2way`, `camellia_dec_blk_2way`.
  - 16-way: `camellia_ecb_enc_16way`, `camellia_ecb_dec_16way`, `camellia_cbc_dec_16way`.
- Inline wrappers expose non-`xor` and `xor` encrypt helpers built on the lower-level scalar and 2-way entry points.

## Control Flow
- The header itself has no runtime logic.
- The inline wrappers normalize the slightly lower-level assembly interface into simpler helper calls used by the glue code.

## Dependencies
- Includes `crypto/b128ops.h`, `linux/crypto.h`, and `linux/kernel.h`.
- Depends on the generic crypto layer for `struct crypto_skcipher` and on the assembly/C implementation for symbol definitions.

## Integration Points
- Included by `camellia_glue.c`, `camellia_aesni_avx_glue.c`, and `camellia_aesni_avx2_glue.c`.
- The context layout defined here is consumed directly by multiple assembly files through hardcoded offsets.
- `camellia_decrypt_cbc_2way` is declared here as a glue helper so vectorized and scalar wrappers can share it.

## Risks
- Any change to `struct camellia_ctx` would require synchronized updates to every assembly file that encodes its offsets manually.
- The header only declares 16-way vector entry points; 32-way AVX2 symbols are declared locally in the AVX2 glue, so the interface surface is split across files.
- Build correctness depends on include-order stability and consistent type visibility from the kernel crypto headers.

## Test/Build Signals
- The header is the primary ABI checkpoint between the C and assembly halves of Camellia support.
- Inline wrappers around `__camellia_enc_blk*` show that the underlying assembly exports intentionally expose a more specialized interface than most callers should use directly.
