# Research: sources/linux/tools/testing/selftests/vfio/lib/include/libvfio/vfio_pci_driver.h

## Purpose
Declares a small driver-ops interface for VFIO PCI devices capable of DMA memcpy and MSI generation.

## Important APIs/Data Structures
Defines `struct vfio_pci_driver_ops` with `probe`, `init`, `remove`, `memcpy_start`, `memcpy_wait`, and `send_msi`; defines `struct vfio_pci_driver` state and wrapper declarations.

## Control Flow
Tests call generic wrappers; selected device-specific ops implement actual hardware programming.

## Dependencies
Depends on Linux VFIO, iommufd, PCI, list, and kselftest headers plus the libvfio implementation files in this directory.

## Integration Points
Forms the public interface consumed by VFIO selftest C programs and device-specific driver implementations.

## Risks
Assertions terminate the process rather than returning recoverable errors. Header macros can evaluate arguments and rely on Linux-specific types. ABI definitions must track kernel UAPI headers.

## Test/Build Signals
Compile-time signal is successful inclusion by tests; runtime signal comes from assertion-driven pass/fail behavior in programs using the API.
