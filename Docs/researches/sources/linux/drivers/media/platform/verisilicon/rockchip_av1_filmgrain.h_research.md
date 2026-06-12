# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_av1_filmgrain.h

## Purpose
This header exposes the Rockchip AV1 film-grain generation functions and their fixed block shapes. It is the caller-facing contract for producing luma and chroma grain templates from parsed AV1 film-grain parameters.

## Important APIs/Data Structures
- `rockchip_av1_generate_luma_grain_block()`: fills a `s32 [73][82]` luma grain block using bit depth, scaling-point count, grain scale, AR coefficients, clamp range, and random seed.
- `rockchip_av1_generate_chroma_grain_block()`: fills `s32 [38][44]` Cb and Cr grain blocks using the luma block, chroma scaling-point counts, chroma AR coefficients, clamp range, luma-scaling flag, and random seed.
- Pointer-to-array parameters encode the required dimensions directly in each function signature.

## Control Flow
There is no runtime control flow in the header. It provides include guards, imports Linux integer types, and declares the two exported generation routines implemented in `rockchip_av1_filmgrain.c`.

## Dependencies
- Includes `<linux/types.h>` for `s32`, `u8`, and `u16`.
- Depends on callers providing AV1 film-grain syntax values in the units expected by the implementation.
- The implementation depends on the fixed dimensions declared here.

## Integration Points
- AV1 decode code includes this header to allocate correctly shaped grain blocks and invoke generation.
- The luma block produced by the first API is also an input to chroma generation when chroma uses luma-derived grain.
- The generated blocks can be handed to the AV1 hardware or postprocessing path that applies film grain.

## Risks
- Fixed dimensions in the signatures are a hard ABI for callers; using incompatible storage will not be safely adaptable at runtime.
- There is no validation layer in the header for AR lag, coefficient count, bit depth, or clamp range.
- Callers must coordinate luma and chroma generation order when chroma scaling from luma is enabled.

## Test/Build Signals
- Build catches missing Linux integer types and incompatible function declarations.
- Unit or conformance tests should instantiate arrays with the declared dimensions and verify deterministic output for known seeds.
- Integration tests should enable AV1 film grain and compare decoded frames or generated templates against reference output.
