# Research: sources/linux/drivers/iommu/iommufd/iommufd_test.h

## Purpose

`iommufd_test.h` defines the private UAPI used by iommufd kernel selftests. It gives userspace tests a single `IOMMU_TEST_CMD` ioctl payload, mock constants, selftest-only hardware data formats, invalidation formats, vIOMMU event formats, and HW queue identifiers.

## Important APIs/Data Structures

- `IOMMU_TEST_CMD` is an ioctl number in the iommufd command range and carries `struct iommu_test_cmd`.
- `enum IOMMU_TEST_OP_*` enumerates test operations such as adding reserved IOVAs, creating mock domains, checking mappings/refcounts/IOTLB/cache state, creating access FDs, testing access pin/RW paths, dirty tracking, IOPF and vIOMMU event injection, PASID attach/replace/detach, and dmabuf get/revoke.
- Mock domain constants define the test aperture, base page size, huge page size, access flags, device flags, IOTLB/cache array sizes, and the reserved PASID value `IOMMU_TEST_PASID_RESERVED`.
- `struct iommu_test_cmd` contains common fields (`size`, `op`, `id`) plus a union of operation-specific parameters and a final `last` field used by ioctl size validation.
- `struct iommu_test_hw_info`, `struct iommu_hwpt_selftest`, `struct iommu_hwpt_invalidate_selftest`, `struct iommu_viommu_selftest`, `struct iommu_viommu_invalidate_selftest`, and `struct iommu_viommu_event_selftest` are selftest data formats for generic iommufd UAPIs.

## Control Flow

Userspace fills `struct iommu_test_cmd`, selects an `op`, and sends `IOMMU_TEST_CMD`. `main.c` dispatches the ioctl to `iommufd_test()` only when `CONFIG_IOMMUFD_TEST` is enabled. `selftest.c` then switches on `op` and interprets the matching union member.

The same header also defines selftest data type IDs used through normal HWPT, vIOMMU, invalidation, event queue, and HW queue ioctls, allowing tests to exercise regular iommufd command paths with mock-driver payloads.

## Dependencies

The header depends on public `linux/iommufd.h` and Linux integer types. It is included by `main.c` for the ioctl union sizing and by `selftest.c` for mock operation definitions.

## Integration Points

The constants here must match static assertions and dispatch cases in `selftest.c`, including access RW flag compatibility with `IOMMUFD_ACCESS_RW_*`. Mock HWPT data IDs are consumed by mock domain allocation and invalidation paths. vIOMMU and HW queue type IDs are consumed by the mock IOMMU ops used by the selftest driver.

## Risks

This is a test-only ABI, but userspace selftests depend on its layout. Reordering fields, changing `last`, or altering flag values without matching `selftest.c` and tools/testing users can break test coverage. Since some constants are deliberately invalid relative to production enums, accidental collision with real enum values would weaken negative-path testing.

## Test/Build Signals

The primary signal is successful compilation with `CONFIG_IOMMUFD_TEST=y` and passing `tools/testing/selftests/iommu` coverage. The static assertions in `selftest.c` catch access flag drift. Normal builds without test support should not expose this ioctl path even though the header remains available in the source tree.
