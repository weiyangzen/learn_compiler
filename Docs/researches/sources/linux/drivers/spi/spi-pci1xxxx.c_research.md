# Research: sources/linux/drivers/spi/spi-pci1xxxx.c

## Purpose

This file implements the Microchip PCI1xxxx SPI bus driver. It supports one or two PCI-backed SPI host instances, interrupt-driven I/O transfers through command/response buffers, optional DMA through a separate BAR on supported revisions, suspend/resume state preservation, and multiple PCI subsystem IDs encoding instance layout.

## Important APIs/data structures

- `struct pci1xxxx_spi` is the parent PCI device state: PCI device, instance count, revision, register BAR, DMA BAR, DMA ISR locks, DMA capability flag, and flexible array of per-instance pointers.
- `struct pci1xxxx_spi_internal` is per-SPI-host state: hardware instance id, IRQs, mode/clock divider, transfer progress flag, DMA SG cursors, completion, SPI controller pointer, parent pointer, active transfer, and saved config bits.
- `pci1xxxx_spi_transfer_with_io()` chunks transfers through 320-byte command/response MMIO buffers.
- `pci1xxxx_spi_transfer_with_dma()` programs DMA channels for SG-based TX and RX.
- `pci1xxxx_spi_isr_io()`, `pci1xxxx_spi_isr_dma()`, `pci1xxxx_spi_isr_dma_rd()`, and `pci1xxxx_spi_isr_dma_wr()` coordinate transfer completion.
- `pci1xxxx_spi_dma_init()` validates revision/function mapping, enables DMA engines, requests DMA IRQ vectors, and configures MSI write data.

## Control flow

PCI probe decodes the number and start index of SPI hardware instances from `driver_data`, allocates parent and per-instance state, enables the PCI device and regions once, maps BAR0, allocates IRQ vectors, unmasks SPI interrupts, requests per-instance or shared IRQs, programs instance selection, allocates/registers one SPI controller per hardware instance, and finally attempts DMA initialization. DMA unsupported returns `-EOPNOTSUPP` and leaves the driver in I/O mode.

For I/O transfers, the driver marks transfer-in-progress, clears pending event bits, chunks TX data into `SPI_MAX_DATA_LEN`, writes each chunk into the command buffer, programs mode/clock/length, sets the GO bit, waits for completion, and optionally copies response bytes from the response buffer. The SPI interrupt either completes the transfer directly or, when DMA is available and RX is active, rings the DMA write doorbell.

For DMA transfers, the driver requires a TX buffer/SG list, records SG cursors, sets mode and divider, programs DMA-to-I/O for the first TX SG entry, rings the DMA read doorbell, and waits for completion. DMA read completion can start the SPI transfer once both sides are ready; the SPI ISR programs the next DMA-from-I/O and next DMA-to-I/O segment; DMA write completion either completes the transfer at the last RX segment or advances to the next segment. Abort flags trigger DMA engine reset and `-ECANCELED`/timeout handling.

Suspend waits for in-progress transfers to finish, stores device-select and MSI-vector-selection bits, suspends each SPI controller, and writes suspend interrupt-mask config. Resume resumes controllers, writes resume config, and restores saved bits.

## Dependencies

The driver depends on PCI managed resources, MSI/INTx IRQ vectors, MMIO, DMA mapping/coherent mask setup, scatterlists from the SPI core, completions, atomic counters, spinlocks for shared DMA interrupt registers, and SPI core internals. DMA requires device revision at least C0, PF0 mapping, BAR2 mapping, and a 64-bit DMA mask.

## Integration points

Each hardware instance is registered as a SPI controller with `transfer_one`, `set_cs`, `can_dma`, 7 chip selects, 8-bit words, mode 0/mode 3, dual RX/TX flags, loopback, and `SPI_CONTROLLER_MUST_TX`. The PCI ID table binds multiple Microchip device/subsystem combinations and encodes instance topology. PM hooks integrate with device sleep through `DEFINE_SIMPLE_DEV_PM_OPS`.

## Risks

DMA state is distributed across SPI, DMA-read, and DMA-write IRQ handlers, so ordering around `dma_completion_count`, SG advancement, and abort flags is delicate. `can_dma` returns the parent capability without inspecting the specific transfer, while the DMA path still requires TX data. Suspend busy-waits with `msleep(20)` until transfers finish. Shared IRQ mode calls all instance handlers and always returns handled. Revision/syslock access must be correct before enabling DMA, and failure paths deliberately fall back to PIO only for unsupported DMA cases.

## Test/build signals

Build signals include `module_pci_driver(pci1xxxx_spi_driver)`, PCI device-table metadata, PM ops, and module metadata. Runtime signals include PCI enable/region/map failures, IRQ vector allocation and request failures, syslock polling, DMA capability fallback warnings, transfer completion timeouts, DMA abort resets, and controller registration return codes.
