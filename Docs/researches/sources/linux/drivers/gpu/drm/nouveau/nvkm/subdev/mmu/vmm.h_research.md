# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.h

## Purpose
Defines the private VMM data model, backend descriptor ABI, page capability flags, PFN encoding, and cross-backend constructor/helper declarations.

## Important APIs/Data Structures
Important structures include `union nvkm_pte_tracker`, `struct nvkm_vmm_pt`, `struct nvkm_vmm_desc_func`, `struct nvkm_vmm_desc`, `struct nvkm_vmm_page`, `struct nvkm_vmm_func`, and `struct nvkm_vmm_join`. It also defines sparse PDE markers and PFN bit masks.

## Control Flow
No executable flow beyond the inline `nvkm_vmm_in_managed_range()`, which checks whether an address range falls in either client-managed region. Runtime behavior is implemented in `vmm.c` and backend VMM files via the function tables declared here.

## Dependencies
Depends on MMU `priv.h` and `core/memory.h`. It declares helpers from NV04, NV50, GF100, GK20A, GM200, and GP100 VMM families.

## Integration Points
This header is the integration contract between VMM core, hardware VMM backends, MMU generation files, BAR/instmem users, and user VMM methods.

## Risks
Descriptor callbacks must match the page-table layout exactly; wrong `bits`, `size`, or `align` values corrupt page tables. PFN bit encodings are shared with users of raw/PFN mapping and must remain stable.

## Test/Build Signals
Build signals are compile-time signature checks across VMM core and backend files. Runtime signals include correct managed-range checks and backend page-size enumeration.
