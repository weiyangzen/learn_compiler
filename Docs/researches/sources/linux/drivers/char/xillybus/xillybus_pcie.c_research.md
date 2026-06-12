# Research: sources/linux/drivers/char/xillybus/xillybus_pcie.c

## Purpose
Provides the PCIe transport frontend for Xillybus. It discovers supported vendor/device IDs, enables the PCI function, maps BAR0, configures DMA and MSI, and hands control to the generic Xillybus core.

## Important APIs/Data Structures
- `xillyids[]`: PCI ID table covering Xilinx, Altera, Actel, and Lattice variants sharing the same device ID.
- `xilly_probe()`: PCI probe path that performs device enablement, BAR mapping, MSI setup, DMA mask selection, and endpoint discovery.
- `xilly_remove()`: teardown path delegating to the generic endpoint remover.
- `struct pci_driver xillybus_driver`: PCI registration object.

## Control Flow
Probe allocates a generic endpoint, enables the PCI device through managed helpers, disables L0s power saving due to packet-drop history, validates BAR0 as MMIO, maps it, marks the device as bus master, enables MSI, requests the IRQ with `xillybus_isr()`, chooses a 32-bit DMA mask when possible and otherwise falls back to 64-bit, then calls `xillybus_endpoint_discovery()`. Remove fetches the endpoint from PCI drvdata and calls the core teardown helper.

## Dependencies
- PCI core, managed PCI resource helpers, MSI support, and DMA-mask negotiation.
- Generic Xillybus core exports for endpoint setup and interrupt handling.

## Integration Points
Like the OF frontend, this file is mostly transport glue. Its main added value relative to `xillybus_of.c` is PCI resource management and the policy choice around DMA masks and MSI usage before entering the core discovery path.

## Risks
The code assumes MSI availability and refuses to continue without it. DMA-mask selection is intentionally conservative because some hardware mishandles 64-bit addresses, so changes here can create subtle data corruption. BAR layout and link-state assumptions are also hardware-sensitive.

## Test/Build Signals
Build signals are PCI ID table registration and successful linkage against managed PCI APIs. Runtime signals include successful enable/map/MSI setup, stable DMA operation under the chosen mask, correct IDT discovery, and clean remove handling.
