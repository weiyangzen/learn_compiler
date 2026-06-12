# Research: sources/linux/drivers/iommu/generic_pt/fmt/defs_vtdss.h

## Purpose
This header defines the type contract for the Intel VT-d second-stage generic page-table format.

## Important APIs/Data Structures
It defines `pt_vaddr_t` and `pt_oaddr_t` as `u64`. `struct vtdss_pt_write_attrs` carries `descriptor_bits` and `gfp`, and `pt_write_attrs` aliases it for generic code.

## Control Flow
The file contains no runtime control flow. It provides compile-time definitions for `vtdss.h`, `pt_defs.h`, and the generated IOMMU operations.

## Dependencies
It includes `linux/generic_pt/common.h` and Linux types. The generic table implementation expects the `gfp` member for allocation and `descriptor_bits` for format-specific permissions.

## Integration Points
`iommu_template.h` includes this file when `PT_FMT` is `vtdss`. The write attributes are filled by `vtdss_pt_iommu_set_prot()` and consumed by table/leaf installation in the format header.

## Risks
The type definitions must stay aligned with VT-d second-stage 64-bit descriptors. Changing address width here would affect range validation, page-size computation, and IOMMU aperture generation.

## Test/Build Signals
Successful `IOMMU_PT_VTDSS` builds prove the generic template accepts the definitions. KUnit uses the resulting attribute structure across 3-, 4-, and 5-level VT-d second-stage configurations.
