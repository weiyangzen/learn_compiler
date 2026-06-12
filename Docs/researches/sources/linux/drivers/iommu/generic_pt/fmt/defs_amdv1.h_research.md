# Research: sources/linux/drivers/iommu/generic_pt/fmt/defs_amdv1.h

## Purpose
This header supplies the AMDv1-specific scalar types and write-attribute structure needed before the generic page-table core and AMDv1 format header are included.

## Important APIs/Data Structures
It defines `pt_vaddr_t` and `pt_oaddr_t` as `u64`, and `struct amdv1pt_write_attrs` with `descriptor_bits` and `gfp`. The macro `pt_write_attrs` aliases the generic format contract to `amdv1pt_write_attrs`.

## Control Flow
The file has no runtime flow. Its definitions are consumed during template expansion by `iommu_template.h`, `pt_defs.h`, and `amdv1.h`.

## Dependencies
It includes `linux/generic_pt/common.h` and Linux integer types. It expects callers to include it before `pt_defs.h` so the generic code sees the correct address and attribute types.

## Integration Points
The header is included through `PT_DEFS_H` in `iommu_template.h`. It is also included directly by `amdv1.h`, making the type contract available for both production and KUnit builds.

## Risks
Any mismatch between these types and AMDv1 descriptor width would corrupt address arithmetic across the template. The `gfp` field is relied on by table allocation paths in `iommu_pt.h`.

## Test/Build Signals
Successful AMDv1 template compilation confirms the generic code can consume these aliases. KUnit map/unmap coverage indirectly verifies that 64-bit VA/OA arithmetic and descriptor attributes work.
