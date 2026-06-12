# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gb100/dev_hshub_base.h

## Purpose
Defines GB100 HSHUB base register addresses and fields for PCIe flush-to-system-memory address programming, including per-HSHUB base selection and EG flush address variants.

## Important APIs/Data Structures
- Macro/register families: `NV_PFB_HSHUB`, `NV_PFB_HSHUB_PCIE`, `NV_PFB_HSHUB_EG`.
- Defines 17 non-guard macro entries in this header.

## Control Flow
Memory-management or flush code selects an HSHUB instance with `NV_PFB_HSHUB(i)`, writes low/high system-memory address registers, and uses the field macros with DRF helpers to place address bits into the hardware-defined ranges.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gb100` registers.
- Register/field families present: `NV_PFB_HSHUB`, `NV_PFB_HSHUB_PCIE`, `NV_PFB_HSHUB_EG`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
Flush-address registers are coherency-sensitive. Wrong instance indexing or address-bit packing can make PCIe/system-memory flush completion signaling unreliable across HSHUB instances.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
