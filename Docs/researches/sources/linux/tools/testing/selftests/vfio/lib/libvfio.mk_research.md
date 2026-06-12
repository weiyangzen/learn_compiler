# Research: sources/linux/tools/testing/selftests/vfio/lib/libvfio.mk

## Purpose
Builds the libvfio object set used by all VFIO selftests.

## Important APIs/Data Structures
Defines `LIBVFIO_SRCDIR`, `LIBVFIO_C`, architecture-gated driver sources, `LIBVFIO_OUTPUT`, `LIBVFIO_O`, object directories, include flags, compile rule, and cleanup outputs.

## Control Flow
Make expands source names to output object paths, creates directories with `mkdir -p`, adds include path, and compiles each library C file into `$(OUTPUT)/libvfio/...`.

## Dependencies
Depends on libvfio public headers, kselftest assertions, Linux VFIO/iommufd UAPI, sysfs PCI layout, `/dev/vfio` or `/dev/iommu`, mmap/ioctl/fd syscalls, and architecture-specific driver sources where applicable.

## Integration Points
This implementation backs all VFIO selftest programs by abstracting device selection, IOMMU mapping, PCI config/BAR/IRQ access, and optional DMA-capable test drivers.

## Risks
Most failures abort the process through assertions. Real hardware and sysfs state are required, so tests can be destructive if devices are not isolated. Mode dispatch relies on fd zero/nonzero conventions and current UAPI semantics.

## Test/Build Signals
Builds into `LIBVFIO_O` via `libvfio.mk`; runtime success is observed through tests that initialize devices, map DMA, issue ioctls, and cleanly close resources.
