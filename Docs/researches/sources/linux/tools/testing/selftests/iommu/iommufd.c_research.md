# Research: sources/linux/tools/testing/selftests/iommu/iommufd.c

## Purpose

`iommufd.c` is the main userspace selftest for the Linux IOMMUFD uAPI. It opens `/dev/iommu` and exercises command validation, IO address-space allocation, user and file-backed mappings, mock device/domain attachment, hardware page-table allocation, dirty tracking, VFIO compatibility, nested translation, virtual IOMMU objects, event/fault queues, hardware queues, and PASID attach/replace/detach behavior.

## Important APIs and Data Structures

- Kselftest harness fixtures: `iommufd`, `change_process`, `iommufd_ioas`, `iommufd_mock_domain`, `iommufd_dirty_tracking`, `vfio_compat_mock_domain`, `iommufd_viommu`, and `iommufd_device_pasid`.
- IOMMUFD ioctls covered directly include `IOMMU_DESTROY`, `IOMMU_OPTION`, `IOMMU_IOAS_ALLOC`, `IOMMU_IOAS_MAP`, `IOMMU_IOAS_MAP_FILE`, `IOMMU_IOAS_UNMAP`, `IOMMU_IOAS_COPY`, `IOMMU_IOAS_IOVA_RANGES`, `IOMMU_IOAS_ALLOW_IOVAS`, `IOMMU_IOAS_CHANGE_PROCESS`, `IOMMU_HWPT_ALLOC`, `IOMMU_HWPT_INVALIDATE`, `IOMMU_HWPT_SET_DIRTY_TRACKING`, `IOMMU_HWPT_GET_DIRTY_BITMAP`, `IOMMU_GET_HW_INFO`, `IOMMU_VIOMMU_ALLOC`, `IOMMU_VDEVICE_ALLOC`, `IOMMU_HW_QUEUE_ALLOC`, `IOMMU_FAULT_QUEUE_ALLOC`, and VFIO compatibility ioctls.
- Test-only APIs are routed through `IOMMU_TEST_CMD` helpers from `iommufd_utils.h`, including mock domain creation, domain replacement, mock ref/map checks, dirty bitmap injection, event triggering, and PASID state checks.
- Shared buffers include aligned anonymous memory, a memfd-backed mapping, page-size globals, and a transparent huge-page size discovered from sysfs.

## Control Flow

The constructor initializes page sizes and shared buffers before the harness runs. Each fixture opens `/dev/iommu`, allocates the needed IOAS/domain/device objects, runs one test body, then closes and validates cleanup via `teardown_iommufd()`. Early tests validate generic command lengths and option handling. IOAS tests then build toward increasingly complex map/unmap, allowed-range, IOVA allocation, copy, access pin/RW, fork, dmabuf, and memory-accounting cases.

Later fixtures attach mock domains and hardware page tables, sweep alignment and file-backed mapping cases, exercise dirty tracking over multiple bitmap sizes, validate VFIO type1 compatibility, allocate nested and IOPF-capable hardware page tables, allocate vIOMMU/vdevice/event/hardware-queue objects, and finish with PASID compatibility and replacement sequencing.

## Dependencies

The file depends on exported Linux IOMMUFD/VFIO headers, `kselftest_harness.h`, `iommufd_utils.h`, the in-kernel selftest driver contract in `drivers/iommu/iommufd/iommufd_test.h`, `/dev/iommu`, `/sys/kernel/mm/transparent_hugepage/hpage_pmd_size`, Linux capabilities, eventfd, mmap/memfd, and a kernel configured with IOMMUFD selftest support.

## Integration Points

This is built by the IOMMU selftest make rules and is run through kselftest. It integrates tightly with the kernel IOMMUFD selftest backend: most domain/device behavior is synthetic but exercises the same userspace ABI and object lifetimes as production IOMMUFD. The VFIO compatibility fixture verifies that IOMMUFD still satisfies legacy VFIO container/group expectations.

## Risks

The test is sensitive to root privileges, `/dev/iommu` availability, kernel config, huge-page availability, RLIMIT/accounting behavior, and exact uAPI structure sizes. It deliberately stresses invalid pointers, partial command lengths, object lifetime cycles, overflow boundaries, and dependency ordering; stale helper definitions or mismatched headers can cause false failures. Several paths allocate large mappings, so constrained machines can skip or fail resource-heavy dirty and huge-page variants.

## Test and Build Signals

Build success requires compiling the IOMMU selftests with current uAPI and selftest headers. Runtime success is a full kselftest pass with no assertion failures, no leaked page references after teardown, expected errno values for negative ioctl cases, correct dirty bitmaps and event sequences, and no kernel WARN/OOPS reports while exercising the mock IOMMUFD backend.
