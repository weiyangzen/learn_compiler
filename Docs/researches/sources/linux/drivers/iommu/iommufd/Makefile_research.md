# Research: sources/linux/drivers/iommu/iommufd/Makefile

## Purpose
This Makefile defines the object composition for the IOMMUFD module and the separate driver-facing helper module/object. It maps Kconfig symbols to built objects.

## Important APIs and Data Structures
- `iommufd-y`: core object list for the main IOMMUFD implementation.
- `iommufd-$(CONFIG_IOMMUFD_TEST)`: conditionally adds `selftest.o`.
- `obj-$(CONFIG_IOMMUFD) += iommufd.o`: builds the main linked object.
- `obj-$(CONFIG_IOMMUFD_DRIVER) += iova_bitmap.o`: builds shared IOVA bitmap helper.
- `iommufd_driver-y := driver.o` and `obj-$(CONFIG_IOMMUFD_DRIVER_CORE) += iommufd_driver.o`: builds exported driver helper code.

## Control Flow
There is no runtime control flow. Kbuild links the listed objects into `iommufd.o` and `iommufd_driver.o` according to selected Kconfig symbols.

## Dependencies
The object list assumes companion source files such as `main.o`, `ioas.o`, `pages.o`, `vfio_compat.o`, and `viommu.o` exist outside this work item. It also depends on Kconfig symbols from `Kconfig` and the broader IOMMUFD driver configuration.

## Integration Points
The Makefile connects the source files in this group to the kernel build: `device.o`, `eventq.o`, `hw_pagetable.o`, and `io_pagetable.o` are part of the main `/dev/iommu` implementation, while `driver.o` is built as `iommufd_driver.o` for symbols used by drivers and IOMMU core integration.

## Risks
Moving objects between `iommufd-y` and `iommufd_driver-y` can break symbol availability or module namespaces. Conditional selftest inclusion must match code guarded by `CONFIG_IOMMUFD_TEST`.

## Test and Build Signals
Build verification is the primary signal: selected configs should produce `iommufd.o`, `iommufd_driver.o`, and optionally `selftest.o`. Link errors would indicate missing object membership or namespace/export mismatches.
