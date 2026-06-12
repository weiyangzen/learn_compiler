# Research: sources/linux/drivers/iommu/iommufd/selftest.c

## Purpose

`selftest.c` provides the in-kernel mock IOMMU driver and `IOMMU_TEST_CMD` implementation used by iommufd selftests. It creates mock devices/domains, validates mappings and refcounts, exercises access APIs, dirty tracking, IOPF, nested HWPT invalidation, PASID attach/replace/detach, vIOMMU events, HW queues, dmabuf revocation, and fault-injection paths.

## Important APIs/Data Structures

- `iommufd_test()` dispatches `IOMMU_TEST_OP_*` commands from `struct iommu_test_cmd`.
- `fail_iommufd` and `iommufd_should_fail()` expose debugfs fault injection used by production code paths.
- `struct mock_iommu_domain`, `struct mock_iommu_domain_nested`, `struct mock_viommu`, `struct mock_hw_queue`, and `struct mock_dev` model the fake IOMMU stack.
- `mock_ops`, `amdv1_mock_ops`, `amdv1_mock_huge_ops`, `amdv1_mock_dirty_ops`, and `domain_nested_ops` implement IOMMU/domain callbacks.
- `struct selftest_obj` owns a mock device binding and is destroyed through the normal iommufd object table.
- `struct selftest_access` and `struct selftest_access_item` back anon-inode access FDs and pinned access ranges.
- `iommufd_test_dma_buf` and `iommufd_test_dmabuf_ops` provide a simple selftest dmabuf exporter.
- `iommufd_test_init()` registers the mock bus, platform device, IOMMU device, and IOPF queue; `iommufd_test_exit()` unregisters them.

## Control Flow

Initialization creates debugfs fault injection, registers a mock platform/IOMMU device and bus, and initializes a mock IOPF queue. Tests create mock devices with `mock_dev_create()`, bind them to an iommufd context, attach to IOAS/HWPTs, and return object IDs to userspace. The dispatch function then routes follow-up commands to check mappings, replace domains, exercise PASID attachment, or destroy objects.

Mock domain allocation uses selftest UAPI payloads to configure default or huge page-table modes, dirty tracking, nested domains, and vIOMMU association. Access tests create anon-inode FDs, attach an `iommufd_access` to an IOAS, pin pages, check returned pages against user VAs, and verify unmap callbacks remove pinned ranges. vIOMMU tests allocate mmap windows, invalidate mock device caches, report vevents, and validate HW queue dependency behavior. Dmabuf tests export kernel memory as a dmabuf and toggle revocation to drive iommufd dmabuf invalidation.

## Dependencies

This file depends on the iommufd core, mock/generic IOMMU page-table helpers, debugfs fault injection, dma-buf, IOPF queue infrastructure, platform devices, xarray, anon inodes, and the selftest UAPI header. It calls regular exported iommufd device/access APIs so tests cover production integration surfaces.

## Integration Points

`main.c` dispatches `IOMMU_TEST_CMD` to `iommufd_test()` and calls `iommufd_test_init()/exit()` at module load/unload. `pages.c` calls `iommufd_should_fail()` and can map selftest dmabufs through `iommufd_test_dma_buf_iommufd_map()`. `ioas.c` calls the syzkaller IOVA conversion helper when test flags are present. vIOMMU core code relies on the mock `viommu_init`, `cache_invalidate`, and HW queue callbacks to validate object flows.

## Risks

Selftest code intentionally drives rare and failing paths, so it must avoid introducing false positives through stale mock state, leaked devices, or mismatched object references. PASID replacement deliberately injects one fake error for PASID 1024, which is useful but fragile if core rollback behavior changes. The access test warns that drivers must serialize unmap-vs-pin carefully; mistakes show up as deadlock or WARN paths. Mock constants must remain synchronized with `iommufd_test.h`.

## Test/Build Signals

This file builds only with `CONFIG_IOMMUFD_TEST`. Strong signals are passing `tools/testing/selftests/iommu`, no debugfs fault-injection leaks, no refcount or lockdep warnings, correct module unload cleanup, and successful coverage of dirty tracking, IOPF, vIOMMU event queues, PASID flows, dmabuf revoke, and access RW/pin tests.
