# Research: sources/linux/include/uapi/linux/pcitest.h

## Purpose
This header defines the ioctl ABI for the PCI endpoint test driver. It lets userspace exercise BAR access, interrupts, data transfer, DMA usage, and endpoint test doorbells.

## Important APIs/Data Structures
Ioctls include `PCITEST_BAR`, INTx/MSI/MSI-X tests, write/read/copy tests, IRQ type set/get, BAR enumeration, doorbell, BAR subrange, and IRQ clearing. IRQ type constants distinguish undefined, INTx, MSI, MSI-X, and auto selection. `PCITEST_FLAGS_USE_DMA` requests DMA-backed transfers. `struct pci_endpoint_test_xfer_param` carries transfer size and flags.

## Control Flow
Userspace opens the endpoint test device and invokes ioctls to select tests. Transfer ioctls pass a size or `pci_endpoint_test_xfer_param` depending on the command/driver expectation. Interrupt ioctls trigger or configure interrupt modes before validation.

## Dependencies
The header relies on ioctl macros from the UAPI include environment but has no explicit includes in this file.

## Integration Points
It integrates with PCI endpoint controller/function test setups and userspace validation tools for endpoint hardware or emulation.

## Risks
The ABI mixes legacy unsigned-long transfer arguments and the newer transfer parameter struct. Interrupt mode availability depends on endpoint and host capabilities. DMA tests require correct memory mapping and platform support.

## Test/Build Signals
Build tests verify ioctl constants and struct availability. Runtime tests should run BAR, read/write/copy with and without DMA, all supported IRQ modes, doorbell, subrange, and clear-IRQ paths against a known PCI endpoint test function.
