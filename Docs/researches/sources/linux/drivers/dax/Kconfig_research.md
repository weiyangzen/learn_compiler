# Research: sources/linux/drivers/dax/Kconfig

## Purpose

This Kconfig file defines the feature matrix for the DAX subsystem. It controls whether generic DAX support is built and whether device-dax, PMEM DAX, HMEM DAX, CXL DAX, fsdev DAX, and kmem-onlining support are enabled.

## Important APIs/Data Structures

- There are no runtime APIs here; the important entities are configuration symbols such as `DAX`, `DEV_DAX`, `DEV_DAX_PMEM`, `DEV_DAX_HMEM`, `DEV_DAX_CXL`, `DEV_DAX_FSDEV`, and `DEV_DAX_KMEM`.
- Dependency and default expressions are substantive because they determine which driver objects in `Makefile` are reachable and which code paths are compiled in later source files.

## Control Flow

Build-time control starts with `menuconfig DAX`. If it is enabled, sub-options selectively include different backends: PMEM through libnvdimm, HMEM through soft-reserved memory, CXL region-backed devdax, fs-dax-compatible devdax, or conversion of dax devices into System RAM through `dax_kmem`.

## Dependencies

- Kconfig symbols from `LIBNVDIMM`, `NVDIMM_DAX`, `EFI_SOFT_RESERVE`, `CXL_*`, `FS_DAX`, `MEMORY_HOTPLUG`, and transparent hugepage support.

## Integration Points

- Directly drives which objects in `drivers/dax/Makefile` are built.
- Indirectly shapes behavior in `bus.c`, `device.c`, `fsdev.c`, `kmem.c`, `pmem.c`, `hmem/*`, and `cxl.c` through `#ifdef` logic and symbol selection.

## Risks

- Several options intentionally overlap, especially HMEM, CXL, and KMEM. Misconfigured dependencies can cause two drivers to compete for the same resource class.
- `DEV_DAX_KMEM` changes the role of DAX devices from dedicated mappings to System RAM onboarding, which is operationally significant and easy to misunderstand from the Kconfig text alone.

## Test/Build Signals

- Build signal: enabling or disabling each symbol should add or remove the corresponding objects from `drivers/dax/Makefile` without unresolved references.
- Runtime signal: the expected sysfs buses, `/dev/dax*` nodes, or kmem hotplug behavior should appear only when the relevant symbols are enabled.

