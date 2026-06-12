# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_ce.h

## Purpose
Defines the GB202 copy-engine graphics-copy-engine mask register and its value field.

## Important APIs/Data Structures
- Macro/register families: `NV_CE_GRCE_MASK`.
- Defines 2 non-guard macro entries in this header.

## Control Flow
Engine discovery or enablement code reads or writes `NV_CE_GRCE_MASK` and interprets the `VALUE` field to decide which copy engines participate in graphics-copy-engine routing.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gb202` registers.
- Register/field families present: `NV_CE_GRCE_MASK`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
A mask mismatch changes engine visibility/routing and may cause copy work to be scheduled to unavailable or unintended CE instances.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
