# Research: sources/linux/tools/testing/selftests/vfio/lib/include/libvfio.h

## Purpose
Umbrella public header for VFIO selftest helpers.

## Important APIs/Data Structures
Includes assertion, IOMMU, IOVA allocator, PCI device, and PCI driver headers; declares `vfio_selftests_get_bdf`, `vfio_selftests_get_bdfs`, and `mmap_reserve`.

## Control Flow
No runtime flow; users include this header to access the library surface.

## Dependencies
Depends on Linux VFIO, iommufd, PCI, list, and kselftest headers plus the libvfio implementation files in this directory.

## Integration Points
Forms the public interface consumed by VFIO selftest C programs and device-specific driver implementations.

## Risks
Assertions terminate the process rather than returning recoverable errors. Header macros can evaluate arguments and rely on Linux-specific types. ABI definitions must track kernel UAPI headers.

## Test/Build Signals
Compile-time signal is successful inclusion by tests; runtime signal comes from assertion-driven pass/fail behavior in programs using the API.
