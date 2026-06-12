# Research: sources/linux/tools/testing/selftests/vfio/lib/include/libvfio/vfio_pci_device.h

## Purpose
Declares the VFIO PCI device abstraction used by tests and device-specific drivers.

## Important APIs/Data Structures
Defines `struct vfio_pci_bar`, `struct vfio_pci_device`, logging macros, config-space read/write macros, IRQ enable/disable helpers, IOVA conversion helpers, device-match helper, and cdev path lookup.

## Control Flow
Inline helpers wrap config access, MSI/MSI-X index selection, nonblocking fd setup, and IOVA lookup through the owning IOMMU.

## Dependencies
Depends on Linux VFIO, iommufd, PCI, list, and kselftest headers plus the libvfio implementation files in this directory.

## Integration Points
Forms the public interface consumed by VFIO selftest C programs and device-specific driver implementations.

## Risks
Assertions terminate the process rather than returning recoverable errors. Header macros can evaluate arguments and rely on Linux-specific types. ABI definitions must track kernel UAPI headers.

## Test/Build Signals
Compile-time signal is successful inclusion by tests; runtime signal comes from assertion-driven pass/fail behavior in programs using the API.
