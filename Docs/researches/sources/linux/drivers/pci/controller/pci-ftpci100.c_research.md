# Research: sources/linux/drivers/pci/controller/pci-ftpci100.c

## Purpose
This file implements support for the Faraday FTPCI100 conventional PCI host controller. It provides type-1 configuration access, memory/I/O aperture programming, optional cascaded INTx handling, DMA range mapping, bus clock handling, and root-bus scanning.

## Important APIs and Data Structures
`struct faraday_pci_variant` describes whether a variant has a cascaded IRQ controller. `struct faraday_pci` stores device, MMIO base, IRQ domain, scanned bus, and bus clock. `faraday_pci_ops` provides config read/write callbacks. `faraday_pci_irq_chip` and `faraday_pci_irqdomain_ops` implement legacy PCI interrupt handling.

## Control Flow
Probe allocates a host bridge, assigns config ops and sysdata, enables `PCLK` and `PCICLK`, maps the controller, programs I/O aperture size when present, enables I/O, memory, and bus mastering in the host bridge, masks/clears interrupts, optionally creates a cascaded INTx domain, checks 33/66 MHz capability and attempts to raise the bus clock, programs up to three DMA ranges into Faraday memory base/size registers, scans the root bus, records bus speed, assigns resources, and adds devices.

## Dependencies
The driver depends on conventional PCI host APIs, OF PCI parsing, OF IRQ, irqdomain and chained IRQ support, platform MMIO mapping, clocks, and Faraday-specific config and control register layout.

## Integration Points
It binds to `faraday,ftpci100` and `faraday,ftpci100-dual`. The regular variant uses a child interrupt-controller node for cascaded INTx; the dual variant skips cascaded IRQ setup. The PCI core uses the driver config ops for type-1 config cycles through `FTPCI_CONFIG` and `FTPCI_DATA`.

## Risks
Memory and I/O window sizes must match the controller's enumerated size codes, or probe fails. DMA range support is limited to three ranges; extras are logged and ignored. The code warns that unaligned PCI memory base bits are truncated. Bus clock upgrade to 66 MHz is attempted only under specific clock/status conditions and may fail.

## Test and Build Signals
Build signals include successful compilation with OF PCI, clock, and IRQ domain support. Runtime signals include successful clock enablement, legal I/O and DMA window programming, cascaded IRQ domain creation when required, bus speed logs, successful `pci_scan_root_bus_bridge()`, resource assignment, and attached PCI devices appearing.
