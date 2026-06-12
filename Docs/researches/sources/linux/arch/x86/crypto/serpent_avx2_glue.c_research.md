# Research: sources/linux/arch/x86/crypto/serpent_avx2_glue.c

## Purpose
This module registers the highest-priority Serpent skcipher implementation in this subset, combining a 16-way AVX2 fast path, an 8-way AVX fallback, and scalar cleanup for ECB and CBC decrypt.

## Important APIs and Data Structures
- `struct skcipher_alg serpent_algs[]` registers `ecb(serpent)` and `cbc(serpent)` with priority 600.
- Key setup uses `__serpent_setkey`.
- AVX2 entry points: `serpent_ecb_enc_16way`, `serpent_ecb_dec_16way`, `serpent_cbc_dec_16way`.
- AVX fallback entry points come from `serpent-avx.h`.
- Scalar fallbacks: `__serpent_encrypt` and `__serpent_decrypt`.

## Control Flow
- `serpent_avx2_init()` requires `X86_FEATURE_AVX2`, `X86_FEATURE_OSXSAVE`, and YMM xstate support before registration.
- ECB encrypt/decrypt walk data using 16-way AVX2 first, then 8-way AVX, then 1-block scalar fallback.
- CBC encrypt remains scalar and serial.
- CBC decrypt sequences through 16-way AVX2, 8-way AVX, and scalar tail handling.

## Dependencies
- Generic Serpent core for key schedule and scalar block operations.
- `serpent-avx.h` for shared 8-way AVX symbols.
- Shared walk/FPU helper macros from `ecb_cbc_helpers.h`.

## Integration Points
- Driver names: `ecb-serpent-avx2` and `cbc-serpent-avx2`.
- Reuses exported 8-way AVX routines from the AVX module, not just local scalar code.
- Exposes the highest `cra_priority` among Serpent drivers in this subset, so it should win algorithm selection when supported.

## Risks
- Multi-tier fallback sequencing increases the chance of boundary bugs between 16-way, 8-way, and scalar tails.
- The module depends on both AVX2 and AVX implementations being correct because the 8-way path is still used for leftovers.
- CPU feature gating must remain aligned with actual instruction usage.

## Test/Build Signals
- Build requires both AVX2 and AVX symbol sets to link successfully.
- Runtime validation should include sizes that trigger all three execution tiers in a single request.
- Load failures distinguish missing AVX2/OSXSAVE from missing xstate support through log messages.
