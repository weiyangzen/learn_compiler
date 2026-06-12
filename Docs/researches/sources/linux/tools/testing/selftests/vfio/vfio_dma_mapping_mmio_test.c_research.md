# Research: sources/linux/tools/testing/selftests/vfio/vfio_dma_mapping_mmio_test.c

## Purpose
Tests whether VFIO/IOMMU modes allow or reject DMA mapping of PCI BAR MMIO mappings, including full BAR, partial BAR, and intentionally misaligned virtual mappings.

## Important APIs/Data Structures
Uses fixtures over all IOMMU modes, `largest_mapped_bar`, `do_mmio_map_test`, libvfio device/IOMMU/IOVA allocator APIs, and `mmap_reserve` for misaligned BAR remap.

## Control Flow
Fixture initializes IOMMU and device, chooses the largest readable/writable mmap-capable BAR, and each test maps a selected BAR virtual range to an allocated IOVA. Legacy VFIO type1 modes are expected to map/unmap successfully; iommufd modes are expected to fail.

## Dependencies
Depends on libvfio, kselftest harness, real PCI devices supplied by argv or `VFIO_SELFTESTS_BDF`, VFIO/iommufd kernel support, sysfs/debugfs paths when used, mmap/ioctl/pthread support, and sufficient privileges.

## Integration Points
Part of the VFIO selftests built by the VFIO Makefile. It exercises the libvfio abstraction against real assignable PCI hardware and multiple IOMMU modes.

## Risks
Tests require device ownership and can affect hardware state. Debugfs Intel IOMMU inspection is optional and platform-specific. HugeTLB variants skip when pages are unavailable. Parallel tests can expose shared-container races.

## Test/Build Signals
Builds as a `TEST_GEN_PROGS` binary. Runtime uses kselftest harness assertions, skips for missing resources, and printed diagnostic/performance lines for successful operations.
