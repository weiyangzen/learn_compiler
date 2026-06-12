# Research: sources/linux/drivers/i2c/busses/i2c-ismt.c

## Purpose

This PCI driver supports Intel SMBus Message Transport (iSMT) controllers in Atom S12xx, Avoton, Denverton, and related Intel devices. It provides an SMBus-only adapter using hardware descriptors, DMA-accessible buffers, and interrupt completions.

## Important APIs/Data Structures

`struct ismt_desc` is the packed hardware descriptor containing target address, command/write length, read length, control, status, retry/result byte counts, and a 64-bit data pointer split into low/high words. `struct ismt_priv` embeds the `i2c_adapter`, PCI BAR mapping, coherent descriptor ring, ring head index, completion, aligned temporary data buffer, and coherent interrupt cause log.

The adapter exposes `.smbus_xfer = ismt_access` and advertises SMBus quick, byte, byte data, word data, process call, block process call, block data, I2C block, and PEC support. PCI IDs are listed in `ismt_ids`.

## Control Flow

Probe enables the PCI device, sets bus mastering, validates BAR0, checks ACPI resource conflicts, maps the BAR, sets a 64-bit DMA mask, allocates coherent descriptor/log memory, initializes hardware registers, sets up MSI or legacy INTx interrupts, and registers the adapter.

`ismt_access()` converts an SMBus transaction into one descriptor. It prepares the DMA buffer for each protocol, sets descriptor control bits for block/I2C/PEC/interrupt/fairness, maps the buffer when needed, submits the descriptor by advancing the firmware head pointer and setting start, then waits up to one second for interrupt completion. After completion it unmaps DMA and calls `ismt_process_desc()` to translate success data or descriptor status bits into I2C/SMBus return codes.

Interrupt handling either acknowledges shared INTx master status bits or handles MSI directly, then completes the transfer.

## Dependencies

The file depends on PCI, DMA mapping/coherent allocation, completions, interrupt APIs, ACPI conflict checks, the I2C/SMBus core, and 64-bit MMIO helpers from `io-64-nonatomic-lo-hi.h`.

## Integration Points

Integration is through `module_pci_driver()`, the Intel PCI device table, and `i2c_add_adapter()`. Firmware/BIOS must expose a usable BAR and not reserve it through ACPI conflicts. Optional module parameter `bus_speed` can override SMBus PHY timing to 80, 100, 400, or 1000 kHz.

## Risks

Descriptor programming and DMA size/direction must exactly match the SMBus command; mistakes can corrupt data or hang the controller. Timeout triggers a hardware kill but still requires correct ring-head advancement. The descriptor ring only has two entries, so concurrent access relies on I2C core serialization. Block read sizes are validated against descriptor `rxbytes`; mismatches return `-EMSGSIZE`. MSI setup falls back to shared INTx, which must filter non-owned interrupts carefully.

## Test/Build Signals

Build signals include successful PCI driver compilation with DMA and 64-bit MMIO helpers. Runtime signals are PCI probe, `"SMBus iSMT adapter at"` adapter naming, MSI or legacy IRQ request success, descriptor completion interrupts, and correct SMBus PEC/block/process-call behavior. Failures commonly surface as `"dma_set_mask fail"`, unusable BAR, interrupt setup failure, timeout, `-ENXIO`, `-EBADMSG`, or `-ETIMEDOUT`.
