# Research: sources/linux/tools/testing/selftests/vfio/lib/iova_allocator.c

## Purpose
Implements monotonically advancing allocation of power-of-two-sized IOVA windows from the IOMMU allowed ranges.

## Important APIs/Data Structures
Defines `iova_allocator_init`, `iova_allocator_cleanup`, and `iova_allocator_alloc` using `struct iommu_iova_range` and overflow checks.

## Control Flow
Initialization snapshots ranges from `iommu_iova_ranges`. Allocation scans current range, aligns the candidate IOVA to requested size, checks end address overflow/range limits, advances offset or range, and returns the selected IOVA.

## Dependencies
Depends on libvfio public headers, kselftest assertions, Linux VFIO/iommufd UAPI, sysfs PCI layout, `/dev/vfio` or `/dev/iommu`, mmap/ioctl/fd syscalls, and architecture-specific driver sources where applicable.

## Integration Points
This implementation backs all VFIO selftest programs by abstracting device selection, IOMMU mapping, PCI config/BAR/IRQ access, and optional DMA-capable test drivers.

## Risks
Most failures abort the process through assertions. Real hardware and sysfs state are required, so tests can be destructive if devices are not isolated. Mode dispatch relies on fd zero/nonzero conventions and current UAPI semantics.

## Test/Build Signals
Builds into `LIBVFIO_O` via `libvfio.mk`; runtime success is observed through tests that initialize devices, map DMA, issue ioctls, and cleanly close resources.
