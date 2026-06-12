# Research: sources/linux/drivers/iommu/amd/iommufd.c

## Purpose

This file provides AMD-specific iommufd and vIOMMU plumbing. It reports AMD IOMMU hardware information to userspace, tells iommufd how much space to allocate for an AMD vIOMMU object, initializes that vIOMMU against a parent protection domain, and removes it from the parent during teardown.

## Important APIs/Data Structures

- `amd_iommufd_hw_info()` allocates and returns `struct iommu_hw_info_amd`, filling `efr` and `efr2` from global AMD feature registers and normalizing the reported type to `IOMMU_HW_INFO_TYPE_AMD`.
- `amd_iommufd_get_viommu_size()` returns `VIOMMU_STRUCT_SIZE(struct amd_iommu_viommu, core)`.
- `amd_iommufd_viommu_init()` initializes `struct amd_iommu_viommu`, including its guest-domain-ID xarray, parent `struct protection_domain`, `viommu->ops`, and insertion into the parent domain's vIOMMU list.
- `amd_iommufd_viommu_destroy()` removes the vIOMMU from the parent list and destroys the gDomID mapping xarray.
- `amd_viommu_ops` currently supplies `.destroy` only; nested domain allocation is assigned elsewhere by AMD nested-domain code.

## Control Flow

Hardware info requests first validate that userspace asked for the default or AMD-specific type, allocate the result, fill feature fields, and return ownership to the caller. vIOMMU creation converts the generic `iommufd_viommu` pointer to `struct amd_iommu_viommu`, initializes its xarray with `XA_FLAGS_ALLOC1`, stores the parent protection domain, assigns AMD vIOMMU ops, and links the vIOMMU into `pdom->viommu_list` under the parent lock. Destroy reverses only that local bookkeeping and destroys the xarray.

## Dependencies

The file depends on `linux/iommu.h`, local AMD IOMMU type definitions, the public `iommufd.h` wrapper, and global AMD feature register variables. It assumes the parent domain is an AMD `struct protection_domain` and uses its spinlock and vIOMMU list.

## Integration Points

`amd_iommu_ops` in `iommu.c` points `.hw_info`, `.get_viommu_size`, and `.viommu_init` at these functions when `CONFIG_AMD_IOMMU_IOMMUFD` enables them through `iommufd.h`. Nested-domain allocation in `nested.c` consumes the `gdomid_array` initialized here, and v1 domain flushing in `iommu.c` walks the parent domain's `viommu_list` populated here.

## Risks

The vIOMMU lifetime relies on nested domains releasing gDomID mappings before `xa_destroy()`. The destroy path removes the vIOMMU from the parent domain but does not perform deep validation of outstanding nested users. The hardware info path exposes global feature registers directly, so callers must interpret them against the same ABI used by AMD IOMMU hardware. The size function ignores `viommu_type`, so unsupported-type filtering must happen at a higher layer or future AMD code.

## Test/Build Signals

The file builds only when `CONFIG_AMD_IOMMU_IOMMUFD` selects it. Expected build signals are successful resolution of `struct amd_iommu_viommu`, `VIOMMU_STRUCT_SIZE`, and `struct iommu_hw_info_amd`. Runtime validation comes from iommufd hardware-info queries returning AMD type/length, vIOMMU creation linking into the parent domain, nested domains sharing `gdomid_array`, and vIOMMU destruction not leaving list or xarray leaks.
