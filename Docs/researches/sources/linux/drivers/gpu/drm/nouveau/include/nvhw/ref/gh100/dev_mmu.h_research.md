# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_mmu.h

## Purpose
Defines GH100 MMU page-table-entry bit layout, aperture values, memory-kind values, compression bits, privilege/readonly/atomic/valid flags, and related PTE masks.

## Important APIs/Data Structures
- Macro/register families: `NV_MMU_PTE_APERTURE`, `NV_MMU_PTE_KIND`, `NV_MMU_VER3_PDE`, `NV_MMU_VER3_DUAL`, `NV_MMU_VER3_PTE`.
- Defines 160 non-guard macro entries in this header.

## Control Flow
VMM/MMU code constructs PTE words by combining aperture, kind, address, compression, access, atomic, and validity fields; hardware then consumes those PTEs for GPU virtual-to-physical translation.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_MMU_PTE_APERTURE`, `NV_MMU_PTE_KIND`, `NV_MMU_VER3_PDE`, `NV_MMU_VER3_DUAL`, `NV_MMU_VER3_PTE`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
PTE layout is one of the highest-risk ABI surfaces in this subset. Any wrong bit range or kind value can corrupt address translation, cache/compression policy, privilege enforcement, or atomic access behavior.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
