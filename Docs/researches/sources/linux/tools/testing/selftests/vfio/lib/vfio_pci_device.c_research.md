# Research: sources/linux/tools/testing/selftests/vfio/lib/vfio_pci_device.c

## Purpose
Implements opening, configuring, mapping, interrupt handling, and cleanup for VFIO PCI devices in both group/container and cdev/iommufd modes.

## Important APIs/Data Structures
Defines IRQ helpers, BAR region query/map/unmap, config access, reset, IOMMU group setup, container setup, cdev path lookup, iommufd bind/attach, `vfio_pci_device_init`, and cleanup.

## Control Flow
Initialization opens the device through the selected IOMMU mode, retrieves device/region/IRQ info, maps mmap-capable BARs with alignment, initializes MSI fd slots, probes a device-specific driver, and returns a populated `vfio_pci_device`. Cleanup removes driver, unmaps BARs, closes fds, and frees state.

## Dependencies
Depends on libvfio public headers, kselftest assertions, Linux VFIO/iommufd UAPI, sysfs PCI layout, `/dev/vfio` or `/dev/iommu`, mmap/ioctl/fd syscalls, and architecture-specific driver sources where applicable.

## Integration Points
This implementation backs all VFIO selftest programs by abstracting device selection, IOMMU mapping, PCI config/BAR/IRQ access, and optional DMA-capable test drivers.

## Risks
Most failures abort the process through assertions. Real hardware and sysfs state are required, so tests can be destructive if devices are not isolated. Mode dispatch relies on fd zero/nonzero conventions and current UAPI semantics.

## Test/Build Signals
Builds into `LIBVFIO_O` via `libvfio.mk`; runtime success is observed through tests that initialize devices, map DMA, issue ioctls, and cleanly close resources.
