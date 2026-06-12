# Research: sources/linux/arch/x86/crypto/aria-aesni-avx-asm_64.S

## Purpose
This file implements 16-way parallel ARIA block and CTR processing on x86_64 using AES-NI-era SIMD techniques, with optional GFNI-accelerated round variants. Its main job is to load 16 ARIA blocks, transform them into a byte-sliced representation, run the ARIA round structure in parallel, convert results back to normal byte order, and support both ECB-like block transforms and CTR-mode keystream generation.

## Important APIs/Data Structures
- Local/internal engines:
  - `__aria_aesni_avx_crypt_16way`
  - `__aria_aesni_avx_ctr_gen_keystream_16way`
  - `__aria_aesni_avx_gfni_crypt_16way`
- Exported typed entry points:
  - `aria_aesni_avx_encrypt_16way`
  - `aria_aesni_avx_decrypt_16way`
  - `aria_aesni_avx_ctr_crypt_16way`
  - `aria_aesni_avx_gfni_encrypt_16way`
  - `aria_aesni_avx_gfni_decrypt_16way`
  - `aria_aesni_avx_gfni_ctr_crypt_16way`
- Important macros and tables:
  - bit-matrix constants and nibble-filter helpers used by ARIA’s S-box linearization
  - `transpose_4x4`, `byteslice_16x16b`, `debyteslice_16x16b`
  - input/output packing helpers `inpack16_pre`, `inpack16_post`, `write_output`
  - `inc_le128` for CTR counter increment
  - round-form macros `aria_fo`, `aria_fe`, `aria_ff` and GFNI variants `aria_fo_gfni`, `aria_fe_gfni`, `aria_ff_gfni`
- Context assumptions:
  - `CTX` points to an ARIA context whose round count and enc/dec round-key offsets are provided via `asm-offsets.h`

## Control Flow
The non-GFNI core path starts in `aria_aesni_avx_encrypt_16way` or `aria_aesni_avx_decrypt_16way`. These load 16 input blocks, byteslice them into sixteen XMM registers, select either `ARIA_CTX_enc_key` or `ARIA_CTX_dec_key`, and call `__aria_aesni_avx_crypt_16way`.

`__aria_aesni_avx_crypt_16way` converts the packed block state into the layout expected by the round macros, then runs alternating FO and FE ARIA rounds. After round 10 it branches on `ARIA_CTX_rounds(CTX)` to choose the 12-round, 14-round, or 16-round schedule used by ARIA-128/192/256. The last stage is `aria_ff`, then `debyteslice_16x16b` converts the 16 parallel states back to ordinary block layout.

CTR processing is split. `__aria_aesni_avx_ctr_gen_keystream_16way` loads the big-endian IV, byte-swaps it into little-endian form for arithmetic, constructs sixteen consecutive counter blocks, writes the updated IV back to memory, and leaves the generated counter blocks in XMM registers and temporary memory. `aria_aesni_avx_ctr_crypt_16way` then encrypts those counters with the encryption round keys and XORs the resulting keystream with sixteen source blocks before storing output.

The GFNI path duplicates the same high-level structure with `__aria_aesni_avx_gfni_crypt_16way` and the `aria_*_gfni_*` round macros. The separate GFNI entry points reuse the same packing, round-count branching, and CTR keystream generator, but substitute GFNI-aware nonlinear-transform implementations.

## Dependencies
- Includes `linux/linkage.h`, `linux/cfi_types.h`, `asm/asm-offsets.h`, and `asm/frame.h`.
- Depends on ARIA context layout exported through `asm-offsets.h`, especially round count plus encryption/decryption key offsets.
- Assumes callers provide full 16-block batches to these 16-way routines; the file itself does not implement scalar cleanup paths.
- GFNI entry points depend on the corresponding GFNI-capable round macros defined earlier in the source.

## Integration Points
- This file is a backend for ARIA algorithm code elsewhere in the x86 crypto tree; the listed entry points are the callable surfaces expected by higher-level ARIA glue.
- Encryption and decryption wrappers select the correct round-key base and otherwise share the same core engine, so higher layers only need to choose the symbol.
- CTR wrappers depend on mutable IV state in memory and expose a batched keystream/XOR primitive to upper layers.
- The GFNI and non-GFNI families are parallel implementations of the same contract, enabling feature-based dispatch outside this file.

## Risks
- The byteslicing and de-byteslicing transforms are structurally dense; any register-order mistake will corrupt all 16 blocks simultaneously.
- Round-count branching is keyed off context metadata, so mismatches between context generation and these offsets would select the wrong terminal rounds.
- CTR IV handling mixes endian conversion, carry propagation, and writeback of the advanced IV; mistakes here would only show up under multi-block streaming workloads.
- The GFNI path is largely duplicated logic with different round macros, which creates maintenance drift risk between the two implementations.
- Because these are 16-way kernels, callers must handle tails correctly outside this file; misuse would not be self-healing.

## Test/Build Signals
- Build signals:
  - successful resolution of `ARIA_CTX_*` offsets from generated headers
  - assembly of both GFNI and non-GFNI round-macro paths
- Behavioral signals:
  - identical outputs between the GFNI and non-GFNI entry points for the same keys and blocks
  - correct IV advancement across repeated CTR calls
  - correct ARIA-128/192/256 behavior through the round-count branches
- Good regression cases:
  - 16-block aligned encrypt/decrypt batches
  - CTR batches spanning carry transitions in the 128-bit counter
  - comparisons against scalar ARIA implementations for the same vectors
