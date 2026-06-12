# Research: sources/linux/tools/testing/selftests/iommu/iommufd_utils.h

## Purpose

`iommufd_utils.h` is the shared helper layer for IOMMUFD selftests. It wraps raw IOMMUFD and selftest ioctls in assertion-friendly helpers, manages shared buffers and memory-limit helpers, provides bit/bitmap utilities, and centralizes cleanup validation for the IOMMUFD tests.

## Important APIs and Data Structures

- Shared globals: `buffer`, `BUFFER_SIZE`, `mfd_buffer`, `mfd`, and `PAGE_SIZE`.
- Utility helpers: `memfd_mmap()`, `set_bit()`, `test_bit()`, `offsetofend()`, `check_refs()`, `EXPECT_ERRNO()`, and `teardown_iommufd()`.
- Core wrappers cover mock domains, domain replacement, HWPT allocation/invalidation, vIOMMU invalidation, access objects, dmabuf get/revoke, IOAS allocation/map/unmap/map-file, memory limits, hardware info, fault queue allocation, IOPF triggering, vIOMMU/vdevice/hardware queue/veventq allocation, vevent reads, and PASID attach/replace/detach/check.
- Dirty tracking helpers include `_test_cmd_set_dirty_tracking()`, `_test_cmd_get_dirty_bitmap()`, `_test_cmd_mock_domain_set_dirty()`, and `_test_mock_dirty_bitmaps()`.

## Control Flow

Most helpers build a uAPI or selftest command struct, issue `ioctl()`, copy output IDs back to callers, and return zero or errno-style failure. Public macros bind the current fixture's `self->fd`, convert expected-success paths into `ASSERT_EQ(0, ...)`, and convert negative tests into `EXPECT_ERRNO()`. Cleanup closes the IOMMUFD fd, reopens `/dev/iommu`, and asks the mock backend to confirm the shared buffer has no unexpected pinned references.

## Dependencies

The header depends on standard POSIX headers, `kselftest_harness.h`, Linux IOMMUFD uAPI structures, and `drivers/iommu/iommufd/iommufd_test.h`. It assumes the including test defines fixture data with `self->fd` and relevant object IDs and that `/dev/iommu` exposes `IOMMU_TEST_CMD`.

## Integration Points

`iommufd.c` and `iommufd_fail_nth.c` include this header to avoid duplicating raw ioctl boilerplate. The helper names encode the contract between userspace tests and the kernel IOMMUFD selftest driver, so they are the primary place to update when the uAPI or mock backend changes.

## Risks

Because many helpers are macros using `self` and `_metadata`, they are tightly coupled to kselftest fixture context and can be hard to reuse outside those tests. A helper with incorrect struct size, flag, or output handling can mask or misreport many downstream failures. The header also contains large inline logic after the include guard, so accidental include-order or duplicate-definition changes require care.

## Test and Build Signals

Build signals are clean compilation of all IOMMUFD selftests against current kernel headers. Runtime signals are correct errno assertions, stable object IDs from helper outputs, successful page-reference checks in teardown, correct dirty bitmap transitions, and successful event/fault queue read/write round trips.
