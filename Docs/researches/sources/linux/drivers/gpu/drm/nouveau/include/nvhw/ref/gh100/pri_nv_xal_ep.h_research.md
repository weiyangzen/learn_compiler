# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/pri_nv_xal_ep.h

## Purpose
Defines GH100 XAL endpoint BAR0 window base shift and BAR0 window address constants.

## Important APIs/Data Structures
- Macro/register families: `NV_XAL_EP_BAR0`.
- Defines 2 non-guard macro entries in this header.

## Control Flow
BAR/window-management code uses the shift to encode a BAR0 window base and writes or reads the associated XAL endpoint window register.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_XAL_EP_BAR0`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
Window-base shifts are address mapping ABI. A bad shift or address constant can map privileged accesses through the wrong BAR0 window.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
