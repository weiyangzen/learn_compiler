# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fb.h

## Purpose
Defines GH100 FBHUB PCIe flush system-memory address fields and the NISO flush address shift used when programming flush addresses.

## Important APIs/Data Structures
- Macro/register families: `NV_PFB_FBHUB_PCIE`.
- Defines 5 non-guard macro entries in this header.

## Control Flow
Flush setup code shifts/partitions the system-memory address, writes low/high FBHUB flush registers, and uses the mask for high address extraction.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_PFB_FBHUB_PCIE`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
The explicit shift means callers must agree on address granularity. Incorrect shifting or high-field masking can break memory flush synchronization.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
