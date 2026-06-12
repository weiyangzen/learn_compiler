# Research: sources/linux/tools/testing/selftests/vfio/vfio_pci_device_test.c

## Purpose
This kselftest validates generic VFIO PCI device behavior against a user-selected PCI BDF: config-space access, BAR mmap setup, MSI/MSI-X eventfd delivery, and device reset support.

## Important APIs/Data Structures
The file uses `kselftest_harness.h` fixtures, `struct iommu`, `struct vfio_pci_device`, `struct vfio_pci_bar`, and VFIO constants such as `VFIO_PCI_MSI_IRQ_INDEX`, `VFIO_PCI_MSIX_IRQ_INDEX`, and `VFIO_DEVICE_FLAGS_RESET`. It relies on `libvfio.h` helpers including `iommu_init()`, `vfio_pci_device_init()`, config read/write helpers, IRQ helpers, and cleanup routines.

## Control Flow
`main()` parses the BDF through `vfio_selftests_get_bdf()` and runs the harness. Fixture setup creates an IOMMU and VFIO PCI device; teardown reverses this. Tests compare sysfs vendor/device IDs with VFIO config space, toggle `PCI_COMMAND_MASTER`, verify mmap-capable BARs are mapped, enable and trigger MSI/MSI-X vectors, and conditionally reset the device.

## Dependencies
It depends on Linux VFIO headers, PCI sysfs entries under `/sys/bus/pci/devices/<bdf>/`, eventfd behavior exposed by libvfio, and a VFIO-capable test device.

## Integration Points
The file integrates with the VFIO selftest library and kselftest harness. It is expected to be built and run as part of `tools/testing/selftests/vfio`.

## Risks
The tests change bus mastering and can trigger interrupts on a real device, so device choice matters. MSI count is capped at 16 to avoid platform limits, but interrupt support and reset support are hardware-dependent and can skip.

## Test/Build Signals
Pass/fail is reported by the kselftest harness. Useful runtime signals include printed vendor/device IDs, BAR mapping messages, MSI/MSI-X enable counts, and skips for unsupported reset or interrupt types.
