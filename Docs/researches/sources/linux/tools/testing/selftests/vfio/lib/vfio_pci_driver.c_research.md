# Research: sources/linux/tools/testing/selftests/vfio/lib/vfio_pci_driver.c

## Purpose
Implements generic dispatch and state checks for optional VFIO PCI device-specific drivers.

## Important APIs/Data Structures
Defines x86 driver registry for `dsa_ops` and `ioat_ops`, `vfio_pci_driver_probe`, state validator `vfio_check_driver_op`, and wrappers for init/remove/memcpy/MSI.

## Control Flow
Probe iterates known ops and stores the last successful driver. Wrapper functions assert valid state transitions, call selected ops, track `initialized` and `memcpy_in_progress`, and enforce max memcpy size/count.

## Dependencies
Depends on libvfio public headers, kselftest assertions, Linux VFIO/iommufd UAPI, sysfs PCI layout, `/dev/vfio` or `/dev/iommu`, mmap/ioctl/fd syscalls, and architecture-specific driver sources where applicable.

## Integration Points
This implementation backs all VFIO selftest programs by abstracting device selection, IOMMU mapping, PCI config/BAR/IRQ access, and optional DMA-capable test drivers.

## Risks
Most failures abort the process through assertions. Real hardware and sysfs state are required, so tests can be destructive if devices are not isolated. Mode dispatch relies on fd zero/nonzero conventions and current UAPI semantics.

## Test/Build Signals
Builds into `LIBVFIO_O` via `libvfio.mk`; runtime success is observed through tests that initialize devices, map DMA, issue ioctls, and cleanly close resources.
