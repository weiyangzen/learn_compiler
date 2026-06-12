# Research: sources/linux/drivers/iommu/amd/iommufd.h

## Purpose

This header provides the AMD IOMMU driver's compile-time interface to optional iommufd support. It lets common AMD code reference iommufd hooks while compiling them to `NULL` when the feature is disabled.

## Important APIs/Data Structures

- `amd_iommufd_hw_info()` is declared when `CONFIG_AMD_IOMMU_IOMMUFD` is enabled and otherwise defined as `NULL`.
- `amd_iommufd_get_viommu_size()` is declared for vIOMMU object sizing and otherwise defined as `NULL`.
- `amd_iommufd_viommu_init()` is declared for vIOMMU initialization and otherwise defined as `NULL`.
- The header itself introduces no data structures; it relies on IOMMU/iommufd types visible through includers.

## Control Flow

There is no runtime control flow. The preprocessor selects between real function declarations and null macro replacements based on `IS_ENABLED(CONFIG_AMD_IOMMU_IOMMUFD)`.

## Dependencies

The header depends on the includer having visible declarations for `struct device`, `struct iommufd_viommu`, `struct iommu_domain`, `struct iommu_user_data`, `enum iommu_hw_info_type`, and `enum iommu_viommu_type`. It is guarded by `AMD_IOMMUFD_H`.

## Integration Points

`iommu.c` includes this header and assigns these symbols into `amd_iommu_ops`. With iommufd disabled, the IOMMU core sees null callbacks. With it enabled, `iommufd.c` supplies the functions and AMD exposes hardware info and vIOMMU support.

## Risks

The null macro fallback is simple but means callers must only use these names as optional callbacks, not as functions to call unconditionally. Missing type visibility in includers would break compilation because the enabled branch contains prototypes with several IOMMU/iommufd types.

## Test/Build Signals

Build both `CONFIG_AMD_IOMMU_IOMMUFD=y` and disabled configurations. The enabled build should link against `iommufd.c`; the disabled build should still compile `iommu.c` with null callback assignments and no unresolved AMD iommufd symbols.
