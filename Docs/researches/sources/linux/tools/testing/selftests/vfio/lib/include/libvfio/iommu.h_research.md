# Research: sources/linux/tools/testing/selftests/vfio/lib/include/libvfio/iommu.h

## Purpose
Declares the VFIO/iommufd IOMMU abstraction, DMA region tracking, IOVA type, mode names, and fixture variant generator.

## Important APIs/Data Structures
Defines `iova_t`, `struct iommu_mode`, `struct dma_region`, `struct iommu`, map/unmap/hva2iova APIs, `iommu_iova_ranges`, mode string macros, and `FIXTURE_VARIANT_ADD_ALL_IOMMU_MODES`.

## Control Flow
Inline wrappers convert internal `__iommu_*` error-returning calls into hard assertions; fixture macro expands tests across five IOMMU modes.

## Dependencies
Depends on Linux VFIO, iommufd, PCI, list, and kselftest headers plus the libvfio implementation files in this directory.

## Integration Points
Forms the public interface consumed by VFIO selftest C programs and device-specific driver implementations.

## Risks
Assertions terminate the process rather than returning recoverable errors. Header macros can evaluate arguments and rely on Linux-specific types. ABI definitions must track kernel UAPI headers.

## Test/Build Signals
Compile-time signal is successful inclusion by tests; runtime signal comes from assertion-driven pass/fail behavior in programs using the API.
