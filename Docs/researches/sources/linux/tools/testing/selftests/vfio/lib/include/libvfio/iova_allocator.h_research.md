# Research: sources/linux/tools/testing/selftests/vfio/lib/include/libvfio/iova_allocator.h

## Purpose
Declares a simple sequential allocator for allowed IOVA ranges returned by an IOMMU.

## Important APIs/Data Structures
Defines `struct iova_allocator` with ranges, count, current range index, and offset; declares init/cleanup/alloc functions.

## Control Flow
No runtime logic in header beyond data layout; implementation allocates aligned IOVAs from sorted ranges.

## Dependencies
Depends on Linux VFIO, iommufd, PCI, list, and kselftest headers plus the libvfio implementation files in this directory.

## Integration Points
Forms the public interface consumed by VFIO selftest C programs and device-specific driver implementations.

## Risks
Assertions terminate the process rather than returning recoverable errors. Header macros can evaluate arguments and rely on Linux-specific types. ABI definitions must track kernel UAPI headers.

## Test/Build Signals
Compile-time signal is successful inclusion by tests; runtime signal comes from assertion-driven pass/fail behavior in programs using the API.
