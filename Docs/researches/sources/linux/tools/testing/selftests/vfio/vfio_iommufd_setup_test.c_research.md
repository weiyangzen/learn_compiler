# Research: sources/linux/tools/testing/selftests/vfio/vfio_iommufd_setup_test.c

## Purpose
Tests VFIO cdev iommufd setup ioctls for bind, get-info preconditions, bad fds, repeated bind rejection, attach/detach, and invalid page-table attach.

## Important APIs/Data Structures
Defines thin ioctl wrappers for `VFIO_DEVICE_BIND_IOMMUFD`, `VFIO_DEVICE_GET_INFO`, `IOMMU_IOAS_ALLOC`, `VFIO_DEVICE_ATTACH_IOMMUFD_PT`, and `VFIO_DEVICE_DETACH_IOMMUFD_PT`; fixture opens cdev and `/dev/iommu`.

## Control Flow
Main resolves a device BDF to a VFIO cdev path. Each test opens fresh fds, performs one scenario, checks zero/nonzero ioctl results, then closes fds.

## Dependencies
Depends on libvfio, kselftest harness, real PCI devices supplied by argv or `VFIO_SELFTESTS_BDF`, VFIO/iommufd kernel support, sysfs/debugfs paths when used, mmap/ioctl/pthread support, and sufficient privileges.

## Integration Points
Part of the VFIO selftests built by the VFIO Makefile. It exercises the libvfio abstraction against real assignable PCI hardware and multiple IOMMU modes.

## Risks
Tests require device ownership and can affect hardware state. Debugfs Intel IOMMU inspection is optional and platform-specific. HugeTLB variants skip when pages are unavailable. Parallel tests can expose shared-container races.

## Test/Build Signals
Builds as a `TEST_GEN_PROGS` binary. Runtime uses kselftest harness assertions, skips for missing resources, and printed diagnostic/performance lines for successful operations.
