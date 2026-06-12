# Research: sources/linux/drivers/misc/pci_endpoint_test.c

## Purpose
Implements the host-side PCI endpoint test driver used to validate endpoint BAR access, interrupts, DMA read/write/copy paths, dynamic inbound doorbells, and BAR subrange mapping.

## Important APIs/Data Structures
`struct pci_endpoint_test` tracks the PCI device, test BAR base, mapped BARs, IRQ completion state, IRQ type/count, capabilities, alignment, and misc device. The userspace ABI is driven by `PCITEST_*` ioctls from `<uapi/linux/pcitest.h>`. Device-specific `struct pci_endpoint_test_data` supplies test-register BAR and alignment overrides.

## Control Flow
Probe enables the PCI device, requests and maps BARs, chooses the test register BAR, allocates an ID/name, reads endpoint capabilities, and registers a misc device. Ioctls serialize on `test->mutex`, reset IRQ completion state, and dispatch to BAR tests, IRQ tests, DMA transfers, IRQ type selection, doorbell, or subrange mapping. Transfer tests allocate aligned buffers, map DMA, program endpoint test registers, wait for completion, and validate status or CRC. Remove frees IRQs/vectors, misc device, names, IDs, BAR mappings, regions, and the PCI device.

## Dependencies
Depends on PCI, MSI/MSI-X/INTx APIs, DMA mapping, misc devices, completions, CRC32, random data, uaccess, and the PCI endpoint test UAPI.

## Integration Points
Pairs with PCI endpoint test firmware/function drivers that implement the register protocol. The PCI ID table covers TI, NXP/Freescale, Synopsys, Renesas, Rockchip, and NVIDIA endpoint test devices, with SR-IOV configured through `pci_sriov_configure_simple`.

## Risks
Some operations use indefinite `wait_for_completion()` and can hang if endpoint firmware fails to interrupt. BAR tests intentionally write over mapped BAR space except reserved/test-register special cases. IRQ type and capability negotiation must match endpoint support.

## Test/Build Signals
Build signal is the `pci-endpoint-test` PCI driver and misc-device ioctl support. Runtime signals include successful `pcitest` ioctl runs for BAR/BARS, INTx/MSI/MSI-X, DMA/non-DMA read/write/copy, doorbell, and subrange tests.
