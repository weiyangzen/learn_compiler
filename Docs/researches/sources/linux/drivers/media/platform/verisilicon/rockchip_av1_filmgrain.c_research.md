# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_av1_filmgrain.c

## Purpose
This file implements deterministic AV1 film-grain block generation for Rockchip AV1 decode support. It builds luma and chroma grain templates from a fixed Gaussian sequence, seeded pseudo-random generation, autoregressive filtering, optional luma-to-chroma coupling, and clamping.

## Important APIs/Data Structures
- `gaussian_sequence[2048]`: static signed Gaussian lookup table indexed by pseudo-random values.
- `clamp()` and `round_power_of_two()`: small numeric helpers for bounded AR-filtered grain values.
- `rockchip_av1_init_random_generator()`: seeds a 16-bit random register for a chroma plane using luma-plane number and frame seed.
- `rockchip_av1_update_random_register()`: advances the 16-bit LFSR-like random register.
- `rockchip_av1_get_random_number()`: extracts an 11-bit lookup index for `gaussian_sequence`.
- `rockchip_av1_generate_luma_grain_block()`: fills and AR-filters a `73 x 82` luma grain block.
- `rockchip_av1_generate_chroma_grain_block()`: fills and AR-filters `38 x 44` Cb/Cr grain blocks, optionally incorporating averaged luma grain.

## Control Flow
Luma generation iterates over the full luma grain block. If luma scaling points exist, each sample advances the random register, indexes `gaussian_sequence`, and right-shifts according to bit depth and grain scale; otherwise it writes zero. A second pass starts from row/column margins and applies autoregressive coefficients over previously generated neighbors, then clamps each updated sample to the configured grain range.

Chroma generation initializes separate random streams for Cb and Cr with plane identifiers 7 and 11. Each plane is filled only when that chroma plane has scaling points or chroma scaling from luma is enabled. The AR pass computes separate weighted sums for Cb and Cr, optionally averages a 2x2 luma neighborhood and applies the final AR coefficient to that average, then clamps enabled chroma samples.

## Dependencies
- Includes `rockchip_av1_filmgrain.h`, which provides Linux integer types and function prototypes.
- No external code is called beyond the local helpers in this file.
- Numeric parameters are supplied by the AV1 decode path from parsed film-grain syntax.

## Integration Points
- AV1 decoder code can call the exported luma/chroma generation functions once per frame when film grain is enabled.
- Generated blocks are intended to be consumed by hardware programming or post-decode film-grain application paths.
- The header exposes exact pointer shapes for callers, making block dimensions part of the integration contract.

## Risks
- The pointer types encode fixed dimensions; callers must pass correctly sized backing arrays.
- `round_power_of_two()` assumes positive shift counts; invalid bitdepth/scale combinations could produce undefined behavior.
- AR coefficient arrays must be long enough for the selected `ar_coeff_lag`; the code trusts caller-provided lag and coefficient pointers.
- Random-register seeding and update must match AV1 expectations exactly for deterministic conformance.
- Chroma luma-neighborhood indexing depends on the luma block margins and fixed block sizes.

## Test/Build Signals
- Build catches prototype or pointer-shape mismatches against the header.
- AV1 film-grain conformance vectors should compare generated luma/chroma templates against expected software output.
- Tests should cover no-point cases, luma-only, chroma-only, chroma-scaling-from-luma, multiple bit depths, and different AR lags.
- Runtime artifacts are visible as incorrect grain intensity, chroma/luma mismatch, or frame-to-frame nondeterminism.
