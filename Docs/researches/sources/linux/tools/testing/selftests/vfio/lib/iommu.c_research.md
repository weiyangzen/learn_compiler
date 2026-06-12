# Research: sources/linux/tools/testing/selftests/vfio/lib/iommu.c

## Purpose
Implements a mode-abstracted IOMMU layer over legacy VFIO type1 containers, iommufd compatibility containers, and native iommufd IOAS.

## Important APIs/Data Structures
Defines mode table/default, `iommu_init/cleanup`, map/unmap/all, HVA-to-IOVA lookup, VFIO/iommufd IOVA range queries, capability-chain walking, and IOAS allocation.

## Control Flow
Initialization opens `/dev/vfio/vfio` or `/dev/iommu`, verifies VFIO API or allocates IOAS, and initializes the mapped-region list. Mapping dispatches to VFIO or iommufd ioctls and tracks regions; unmap removes list entries; range queries normalize/sort allowed IOVA ranges.

## Dependencies
Depends on libvfio public headers, kselftest assertions, Linux VFIO/iommufd UAPI, sysfs PCI layout, `/dev/vfio` or `/dev/iommu`, mmap/ioctl/fd syscalls, and architecture-specific driver sources where applicable.

## Integration Points
This implementation backs all VFIO selftest programs by abstracting device selection, IOMMU mapping, PCI config/BAR/IRQ access, and optional DMA-capable test drivers.

## Risks
Most failures abort the process through assertions. Real hardware and sysfs state are required, so tests can be destructive if devices are not isolated. Mode dispatch relies on fd zero/nonzero conventions and current UAPI semantics.

## Test/Build Signals
Builds into `LIBVFIO_O` via `libvfio.mk`; runtime success is observed through tests that initialize devices, map DMA, issue ioctls, and cleanly close resources.
