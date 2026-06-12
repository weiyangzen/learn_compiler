# Research: sources/linux/drivers/iommu/iommufd/Kconfig

## Purpose
This Kconfig fragment defines the build-time configuration for IOMMUFD, the userspace API for managing IOMMU-backed IO page tables and related objects. It also defines compatibility and selftest options.

## Important APIs and Data Structures
- `config IOMMUFD_DRIVER_CORE`: internal bool selected when either the userspace IOMMUFD module or driver-side IOMMUFD support is enabled.
- `config IOMMUFD`: tristate user-visible option for `/dev/iommu`.
- `config IOMMUFD_VFIO_CONTAINER`: optional legacy `/dev/vfio/vfio` compatibility provider.
- `config IOMMUFD_TEST`: debug/selftest support gated by fault injection, runtime testing, debug kernel, and AMDv1 page-table support.

## Control Flow
Kconfig selection controls which object files from the Makefile are compiled. Enabling `IOMMUFD` selects interval tree support and `IOMMU_API`. Enabling test support selects `IOMMUFD_DRIVER` and DMA shared buffer support. The compatibility option is only available under `IOMMUFD` and when VFIO group support exists without the native VFIO container.

## Dependencies
The configuration depends on generic interval tree libraries, the IOMMU core API, VFIO group/container configuration for compatibility mode, debug/fault-injection/runtime-testing infrastructure for tests, DMA-BUF support for tests, and AMDv1 IOMMU page-table support for the selftest configuration.

## Integration Points
The options feed `drivers/iommu/iommufd/Makefile`. `IOMMUFD` builds the main userspace device implementation, `IOMMUFD_DRIVER_CORE` builds `driver.o` for shared driver-facing exports, and `IOMMUFD_TEST` adds selftest objects and enables test-only paths in the code.

## Risks
The compatibility option is explicitly incomplete and may not match native VFIO container behavior. Test support is marked dangerous and should not be enabled outside selftest contexts. Incorrect dependency combinations can leave driver-facing exports unavailable to in-kernel IOMMUFD users.

## Test and Build Signals
Build signals are Kconfig resolution and expected object inclusion. Runtime signals include `/dev/iommu` availability when `IOMMUFD` is enabled, optional VFIO container emulation only when configured, and `tools/testing/selftests/iommu` coverage when `IOMMUFD_TEST` is enabled.
