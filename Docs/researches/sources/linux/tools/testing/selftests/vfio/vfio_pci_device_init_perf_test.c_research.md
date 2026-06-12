# Research: sources/linux/tools/testing/selftests/vfio/vfio_pci_device_init_perf_test.c

## Purpose
Measures parallel initialization latency for one or more VFIO PCI devices across all IOMMU modes.

## Important APIs/Data Structures
Uses global BDF array, `struct thread_args`, timespec conversion/min/max helpers, pthread barrier/thread APIs, `vfio_pci_device_init`, and `vfio_pci_device_cleanup`.

## Control Flow
Fixture creates one shared IOMMU, thread arrays, and a barrier. Test launches one thread per device; threads synchronize, time device initialization, synchronize again, clean up devices, and the main test prints wall/min/max/average init durations.

## Dependencies
Depends on libvfio, kselftest harness, real PCI devices supplied by argv or `VFIO_SELFTESTS_BDF`, VFIO/iommufd kernel support, sysfs/debugfs paths when used, mmap/ioctl/pthread support, and sufficient privileges.

## Integration Points
Part of the VFIO selftests built by the VFIO Makefile. It exercises the libvfio abstraction against real assignable PCI hardware and multiple IOMMU modes.

## Risks
Tests require device ownership and can affect hardware state. Debugfs Intel IOMMU inspection is optional and platform-specific. HugeTLB variants skip when pages are unavailable. Parallel tests can expose shared-container races.

## Test/Build Signals
Builds as a `TEST_GEN_PROGS` binary. Runtime uses kselftest harness assertions, skips for missing resources, and printed diagnostic/performance lines for successful operations.
