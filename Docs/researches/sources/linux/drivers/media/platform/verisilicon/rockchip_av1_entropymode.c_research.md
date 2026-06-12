# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_av1_entropymode.c

## Purpose
This file supplies Rockchip AV1 default entropy CDF tables and helper routines for initializing, selecting, and storing AV1 probability contexts. Most of the file is static default CDF data derived from AV1 entropy models; the executable portion copies those defaults into `struct av1cdfs` and manages per-reference-frame CDF state.

## Important APIs/Data Structures
- `AOM_CDF*` macros and `AOM_ICDF`: construct inverse-CDF table initializers from numeric probabilities.
- Static default CDF arrays for keyframe modes, intra/inter prediction, partitions, transform types/sizes, references, motion modes, palettes, CFL, delta Q/LF, skip, coefficient base/BR/EOB, and motion vectors.
- `rockchip_av1_get_q_ctx()`: maps base quantizer to one of four coefficient-CDF contexts.
- `rockchip_av1_default_coeff_probs()`: copies quantizer-selected default coefficient CDFs into an `av1cdfs` instance.
- `rockchip_av1_set_default_cdfs()`: initializes non-coefficient and motion-vector CDFs in `struct av1cdfs` plus intrabc/non-DV `struct mvcdfs`.
- `rockchip_av1_get_cdfs()`: points the active AV1 decode context at the CDF set for a reference index.
- `rockchip_av1_store_cdfs()`: copies active CDFs into every refreshed reference slot.

## Control Flow
Default coefficient initialization selects a quantizer context with thresholds `<=20`, `<=60`, `<=120`, and higher, then performs a sequence of `memcpy()` calls for all coefficient-related groups. Full default initialization copies each static default table into its matching field in `struct av1cdfs`, and separately initializes `cdfs_ndvc` with the motion-vector defaults used for intrabc/non-DV paths.

During decode state management, `rockchip_av1_get_cdfs()` does not copy data; it simply assigns `av1_dec->cdfs` and `av1_dec->cdfs_ndvc` to the stored CDF slot selected by `ref_idx`. After a frame, `rockchip_av1_store_cdfs()` scans all `NUM_REF_FRAMES` bits in `refresh_frame_flags` and copies the active CDF structures into refreshed slots unless the slot already aliases the active pointer.

## Dependencies
- Includes `rockchip_av1_entropymode.h` for constants, enums, `struct av1cdfs`, `struct mvcdfs`, and exported prototypes.
- Uses `struct hantro_ctx` through `ctx->av1_dec` fields, which are declared outside this file.
- Uses kernel `memcpy()` and fixed-width integer types from the include chain.
- The coefficient and entropy table dimensions must match the AV1 hardware context layout declared in the header.

## Integration Points
- AV1 decoder initialization can call `rockchip_av1_set_default_cdfs()` and `rockchip_av1_default_coeff_probs()` to seed hardware CDF memory.
- Per-frame AV1 reference handling calls `rockchip_av1_get_cdfs()` before decode and `rockchip_av1_store_cdfs()` after decode according to refresh flags.
- The hardware run path likely uploads or points to the active `av1_dec->cdfs` and `av1_dec->cdfs_ndvc` structures.
- `rockchip_av1_entropymode.h` exposes the functions to other Hantro/Rockchip AV1 decoder files.

## Risks
- The table data is large and dimension-sensitive; a single wrong initializer can produce subtle decode artifacts rather than build failures.
- `memcpy()` sizes rely on destination field sizes matching source table dimensions; header changes must be reflected here.
- `rockchip_av1_get_cdfs()` trusts `ref_idx` and does not range-check it in this file.
- `rockchip_av1_store_cdfs()` skips copying when the refreshed slot is the active object; this depends on pointer identity being a sufficient alias test.
- Quantizer context thresholds in `rockchip_av1_get_q_ctx()` directly choose coefficient defaults and can affect all coefficient adaptation behavior.

## Test/Build Signals
- Build catches mismatched CDF field names and some incompatible array sizes.
- AV1 conformance streams covering keyframes, inter frames, intrabc, palettes, CFL, transform variations, and coefficient adaptation are the primary functional signal.
- Reference-refresh tests should verify CDF state is retained and propagated across all eight reference slots.
- Hardware decode mismatches against a software AV1 decoder are strong evidence of table, copy-size, or reference-CDF state issues.
