# Research: sources/linux/tools/testing/selftests/vfio/vfio_dma_mapping_test.c

## Purpose
Tests DMA map/unmap behavior for anonymous and HugeTLB memory across all IOMMU modes, verifies HVA-to-IOVA tracking, optionally inspects Intel IOMMU debugfs page-table levels, and checks range/unmap overflow cases.

## Important APIs/Data Structures
Defines debugfs parser helpers, fixtures for mapping variants and limit tests, uses `iommu_map`, `__iommu_unmap`, `__iommu_unmap_all`, `iommu_iova_ranges`, `iova_allocator_alloc`, and `to_iova`.

## Control Flow
The main mapping test mmaps memory, allocates IOVA, maps it, verifies translation, optionally reads Intel `domain_translation_struct`, asserts expected page-table level for 4K/2M/1G, unmaps, and verifies removal. Limit tests map near the last allowed IOVA, unmap by range/all, and expect `-EOVERFLOW` on wraparound inputs.

## Dependencies
Depends on libvfio, kselftest harness, real PCI devices supplied by argv or `VFIO_SELFTESTS_BDF`, VFIO/iommufd kernel support, sysfs/debugfs paths when used, mmap/ioctl/pthread support, and sufficient privileges.

## Integration Points
Part of the VFIO selftests built by the VFIO Makefile. It exercises the libvfio abstraction against real assignable PCI hardware and multiple IOMMU modes.

## Risks
Tests require device ownership and can affect hardware state. Debugfs Intel IOMMU inspection is optional and platform-specific. HugeTLB variants skip when pages are unavailable. Parallel tests can expose shared-container races.

## Test/Build Signals
Builds as a `TEST_GEN_PROGS` binary. Runtime uses kselftest harness assertions, skips for missing resources, and printed diagnostic/performance lines for successful operations.
