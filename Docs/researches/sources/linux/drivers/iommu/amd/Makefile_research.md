# Research: sources/linux/drivers/iommu/amd/Makefile

## Purpose
This Makefile defines which AMD IOMMU implementation objects are linked for the AMD driver and which optional feature objects are included.

## Important APIs/Data Structures
The base `obj-y` list includes `iommu.o`, `init.o`, `quirks.o`, `ppr.o`, and `pasid.o`. Optional `obj-$(CONFIG_AMD_IOMMU_IOMMUFD)` adds `iommufd.o` and `nested.o`; optional `obj-$(CONFIG_AMD_IOMMU_DEBUGFS)` adds `debugfs.o`.

## Control Flow
When the parent Makefile enters the AMD directory because `CONFIG_AMD_IOMMU` is enabled, kbuild always builds the base objects listed in `obj-y`. Optional AMD IOMMUFD and debugfs objects are added only when their symbols are enabled.

## Dependencies
The file depends on `CONFIG_AMD_IOMMU` at the parent directory level, and on optional symbols from `drivers/iommu/amd/Kconfig`. The base object set assumes shared headers such as `amd_iommu.h` and `amd_iommu_types.h`.

## Integration Points
This is the build routing for AMD's split implementation: initialization, core IOMMU ops, quirks, page request handling, PASID handling, optional nested/IOMMUFD support, and optional debugfs inspection are compiled as separate units but linked into the built-in AMD IOMMU driver.

## Risks
Because base objects are unconditional once the directory is selected, any new mandatory source file must be added here or symbols will be missing. Optional files must keep their exported declarations stubbed or guarded in headers so disabled configs still compile.

## Test/Build Signals
Build signals include successful AMD IOMMU builds with only base support, with `CONFIG_AMD_IOMMU_DEBUGFS`, with `CONFIG_AMD_IOMMU_IOMMUFD`, and with both optional features enabled. Link errors would indicate missing object inclusion or incorrect config guards.
