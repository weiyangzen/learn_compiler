# Research: sources/linux/tools/testing/selftests/vfio/vfio_pci_driver_test.c

## Purpose
This selftest exercises a VFIO PCI selftest driver exposed by a selected device. It validates driver initialization/removal, DMA memcpy behavior, unmapped IOVA handling, explicit MSI generation, and long-running DMA stress.

## Important APIs/Data Structures
The main fixture owns `struct iommu`, `struct vfio_pci_device`, `struct iova_allocator`, a mapped `struct dma_region`, source/destination virtual addresses, IOVAs, an unmapped IOVA, and an MSI eventfd. Helper functions `region_setup()` and `region_teardown()` allocate anonymous memory, allocate IOVA space, and map/unmap through the IOMMU.

## Control Flow
Fixture setup initializes the selected IOMMU mode, VFIO device, IOVA allocator, a 1 GiB memcpy region, and a 2 MiB driver control region. It initializes the device driver, chooses the driver MSI, and computes source/destination IOVAs. Tests repeatedly remove/reinit the driver, perform successful memcpy, attempt DMA from/to an unmapped IOVA, send MSI, mix DMA and MSI operations, and run a bounded memcpy storm with a 60-second timeout.

## Dependencies
The test requires `libvfio.h`, an IOMMU mode supported by the environment, a PCI device with selftest driver operations, anonymous `mmap()`, and VFIO DMA mapping.

## Integration Points
`FIXTURE_VARIANT_ADD_ALL_IOMMU_MODES()` connects this test to all configured IOMMU modes. `device_has_selftests_driver()` gates the harness with `KSFT_SKIP` when the selected BDF lacks driver ops.

## Risks
The test maps large memory regions and can issue up to 250 GiB of DMA traffic. Some hardware may not report unmapped IOVA access failures, so those tests only assert that no MSI is delivered.

## Test/Build Signals
Build success depends on the VFIO selftest support library. Runtime output includes skip messages for missing selftest driver, memcpy storm count/size, and kselftest pass/fail results.
