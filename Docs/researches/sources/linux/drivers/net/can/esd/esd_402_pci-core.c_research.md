# Research: sources/linux/drivers/net/can/esd/esd_402_pci-core.c

## Purpose
PCI card wrapper for esd CAN-PCI(e)/402 family boards with ESDACC cores. It handles PCI enablement, BAR mapping, FPGA/card initialization, coherent DMA setup, interrupt/MSI configuration, and per-core CAN netdevice registration.

## Important APIs/data structures
`struct pci402_card` tracks mapped I/O, PCIe endpoint address area, coherent DMA buffer and handle, overview state, core array, and MSI state. Static bit timing constants describe classic and CAN-FD-capable ESDACC register limits. Netdevice ops delegate to `acc_open()`, `acc_close()`, `acc_start_xmit()`, and timestamp helpers.

## Control flow
Probe enables the PCI device, allocates card state, requests regions, maps BAR0, initializes the FPGA overview, verifies version/timestamp/core limits, initializes DMA bus-master pointers and PCI master mode, configures MSI or shared IRQ forwarding, and allocates/registers one CAN netdevice per active core. Remove reverses interrupt setup, unregisters cores, disables DMA, unmaps BARs, releases regions, and disables PCI. Core initialization reads each TX FIFO size, allocates echo slots to match, fills CAN private callbacks/capabilities, and registers the device.

## Dependencies
It depends on PCI, DMA mapping, IRQ/MSI, netdevice and ethtool APIs, SocketCAN helpers, and ESDACC shared functions from `esdacc.h`.

## Integration points
The wrapper maps card resources into `struct acc_ov` and `struct acc_core` used by `esdacc.c`. The interrupt handler calls `acc_card_interrupt()` to process DMA bus-master messages. Registered CAN devices expose hardware timestamps through generic CAN timestamp callbacks.

## Risks
The hardware timestamp frequency is hard-required to be 80 MHz. CAN-FD feature detection currently warns that CAN FD is not supported by the driver, despite using expanded timing constants. DMA buffer alignment and size assumptions are tied to the FPGA bus-master message layout. Initialization order matters because interrupts depend on DMA pointers and MSI programming.

## Test/build signals
Runtime signals include FPGA version/frequency/core-count validation, DMA allocation success, MSI preparation logs or fallback, per-core registration logs, interrupt handling through bus-master counters, and clean teardown without leaked netdevices or DMA mappings.
