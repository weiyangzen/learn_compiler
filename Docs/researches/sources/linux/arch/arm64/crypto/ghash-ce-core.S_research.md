# Research: sources/linux/arch/arm64/crypto/ghash-ce-core.S

## Purpose
This assembly file implements the ARMv8 Crypto Extension backend for GHASH and AES-GCM. It provides PMULL-based GHASH update routines plus fused AES-GCM encrypt/decrypt kernels that combine counter-mode AES with authentication updates.

## Important APIs/Data Structures
- Exported entry points are `pmull_ghash_update_p64`, `pmull_gcm_encrypt`, and `pmull_gcm_decrypt`.
- Internal helpers such as `pmull_gcm_ghash_4x` and `pmull_gcm_enc_4x` handle four-block batches for throughput.
- Macro families `__pmull_pre_p64`, `__pmull_reduce_p64`, `load_round_keys`, and `enc_qround` encode the GHASH multiply/reduce pipeline and AES round execution.
- The GCM helpers consume a precomputed GHASH table `h[4][2]`, digest state, counter block, round keys, and optional final-length block/tag inputs.

## Control Flow
- `pmull_ghash_update_p64` loads the current GHASH accumulator, optionally processes a head block, then iterates over four-block groups before falling back to single-block multiplication and reduction.
- The GHASH code byte-swaps blocks on little-endian kernels, performs carryless multiplication with `pmull`/`pmull2`, and reduces back into GF(2^128).
- `pmull_gcm_encrypt` and `pmull_gcm_decrypt` expand to the shared `pmull_gcm_do_crypt` macro, which sequences AES counter generation, payload XOR, GHASH updates, and optional final tag work.
- `pmull_gcm_enc_4x` generates four AES keystream blocks in parallel by loading round keys once and running the AES round macros across four vector states.
- `pmull_gcm_ghash_4x` accumulates up to four ciphertext/auth blocks into one GHASH reduction step.

## Dependencies
- Includes `linux/linkage.h` and `asm/assembler.h`.
- Requires ARMv8 Crypto Extensions, specifically AES and PMULL instructions.
- Relies on the caller to provide precomputed reflected GHASH powers and an expanded AES key schedule.

## Integration Points
- Called from `ghash-ce-glue.c`, which builds the GHASH table, feeds scatterwalk data, and registers the AEAD algorithms.
- Shares ABI and block formatting with the generic Linux GCM implementation: 16-byte blocks, big-endian length block, and RFC4106 IV conventions handled in C.
- The four-way helper layout is tuned to the arm64 crypto feature set and is not independently visible to the crypto API.

## Risks
- AES-GCM code combines confidentiality and authentication in a single assembly pipeline; mistakes can break either ciphertext or tag generation without obvious local symptoms.
- Endian conversions are distributed through the macros and must stay matched to the C-side GHASH table construction.
- The decrypt path returns an authentication result through integer status while also streaming plaintext; ordering mistakes could leak unauthenticated output semantics.
- The fused implementation is performance-oriented and register-dense, so maintenance risk is high when changing call signatures or round-key layout.

## Test/Build Signals
- The glue layer only enables this backend when both `ASIMD` and `PMULL` CPU features are present.
- Link-time validation comes from explicit assembler symbol declarations in `ghash-ce-glue.c`.
- Runtime validation is provided by crypto API self-tests for `gcm(aes)` and `rfc4106(gcm(aes))`, including tag verification paths.
