# Research: sources/linux/tools/testing/selftests/vfio/lib/libvfio.c

## Purpose
Implements generic libvfio utilities for selecting test PCI BDFs and reserving aligned virtual address ranges.

## Important APIs/Data Structures
Defines BDF validation/parsing helpers, `vfio_selftests_get_bdfs`, `vfio_selftests_get_bdf`, and `mmap_reserve`.

## Control Flow
BDF selection first consumes trailing BDF-looking argv entries, then falls back to `VFIO_SELFTESTS_BDF`, otherwise prints usage and exits skip. `mmap_reserve` overmaps with `PROT_NONE`, computes an aligned subrange satisfying offset, and unmaps unused leading/trailing parts.

## Dependencies
Depends on libvfio public headers, kselftest assertions, Linux VFIO/iommufd UAPI, sysfs PCI layout, `/dev/vfio` or `/dev/iommu`, mmap/ioctl/fd syscalls, and architecture-specific driver sources where applicable.

## Integration Points
This implementation backs all VFIO selftest programs by abstracting device selection, IOMMU mapping, PCI config/BAR/IRQ access, and optional DMA-capable test drivers.

## Risks
Most failures abort the process through assertions. Real hardware and sysfs state are required, so tests can be destructive if devices are not isolated. Mode dispatch relies on fd zero/nonzero conventions and current UAPI semantics.

## Test/Build Signals
Builds into `LIBVFIO_O` via `libvfio.mk`; runtime success is observed through tests that initialize devices, map DMA, issue ioctls, and cleanly close resources.
