# Research: sources/linux/arch/x86/crypto/serpent_avx_glue.c

## Purpose
This glue module registers the AVX Serpent skcipher drivers and exports the shared 8-way AVX assembly entry points for reuse by the AVX2 glue layer.

## Important APIs and Data Structures
- Exported symbols:
  - `serpent_ecb_enc_8way_avx`
  - `serpent_ecb_dec_8way_avx`
  - `serpent_cbc_dec_8way_avx`
- `struct skcipher_alg serpent_algs[]` registers ECB/CBC variants with priority 500.
- Key setup uses `__serpent_setkey`.
- Scalar fallbacks use `__serpent_encrypt` and `__serpent_decrypt`.

## Control Flow
- Init checks SSE+YMM xstate support and then registers the AVX-backed algorithms.
- ECB paths process requests in 8-block AVX groups followed by scalar leftovers.
- CBC encrypt is scalar; CBC decrypt uses 8-block AVX groups plus scalar tail cleanup.
- The module exit path simply unregisters the skcipher table.

## Dependencies
- Generic Serpent key schedule and scalar block functions.
- AVX assembly implementation declared in `serpent-avx.h`.
- Shared walker/FPU macros from `ecb_cbc_helpers.h`.

## Integration Points
- Driver names are `ecb-serpent-avx` and `cbc-serpent-avx`.
- Exported AVX symbols are consumed by `serpent_avx2_glue.c`.
- Priority 500 positions it above SSE2 Serpent but below AVX2 Serpent.

## Risks
- Exporting assembly helpers creates an inter-module ABI that must stay stable for the AVX2 wrapper.
- Mode behavior is asymmetric because CBC encrypt is scalar while decrypt is vectorized.
- Any bug in the 8-way AVX assembly will affect both this driver and the AVX2 fallback path.

## Test/Build Signals
- Build requires exportable AVX assembly symbols and successful linkage.
- Good tests include AVX-only systems without AVX2, plus sizes that force both AVX and scalar execution.
