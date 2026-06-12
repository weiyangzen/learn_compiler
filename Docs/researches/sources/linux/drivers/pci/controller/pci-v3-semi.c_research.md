# Research: sources/linux/drivers/pci/controller/pci-v3-semi.c

## Purpose
This file supports the V3 Semiconductor V360EPC-style local-bus-to-PCI bridge, especially ARM Integrator/AP integration. It programs local-bus windows for PCI memory, I/O, config cycles, and inbound DMA ranges, then registers a PCI host bridge.

## Important APIs/data structures
`struct v3_pci` holds the device pointer, bridge registers, temporary config mapping, local addresses for non-prefetchable and prefetchable PCI memory, bus addresses, and optional Integrator syscon regmap. `v3_pci_ops` implements config reads and writes through `v3_map_bus()`, `v3_pci_read_config()`, and `v3_pci_write_config()`. Resource setup is split across `v3_pci_setup_resource()`, `v3_get_dma_range_config()`, and `v3_pci_parse_map_dma_ranges()`.

## Control flow
Probe enables the bridge clock, maps V3 registers and the 16 MiB config window, requests an error IRQ, unlocks and resets the bridge, configures local-bus protocol and PCI command bits, programs host windows from `host->windows`, programs up to two inbound DMA ranges, configures FIFO priority and error interrupts, performs Integrator-specific syscon reset handling when compatible, releases PCI reset, locks the system register, and calls `pci_host_probe()`.

Each config access temporarily enlarges one memory window and repurposes another as the config window. The access is then performed through generic config helpers, and `v3_unmap_bus()` restores prefetchable memory mapping and shrinks the non-prefetchable window.

## Dependencies
The driver depends on platform resources, clock APIs, IRQ APIs, PCI host bridge helpers, OF PCI ranges and DMA ranges, syscon/regmap for Integrator AP, and low-level MMIO accessors. The hardware model assumes fixed 256 MiB non-prefetchable and prefetchable memory windows plus a 16 MiB config mapping.

## Integration points
The built-in platform driver matches `v3,v360epc-pci`. It integrates with the generic PCI core through `devm_pci_alloc_host_bridge()`, `host->ops = &v3_pci_ops`, `host->sysdata = v3`, and `pci_host_probe()`. The optional Integrator path uses the `arm,integrator-ap-syscon` syscon and recognizes `arm,integrator-ap-pci`.

## Risks
Config access depends on reprogramming shared address-translation windows around each access; any unexpected concurrent access or missing restore would corrupt memory-window mappings. The resource parser requires exact window sizes and adjacency for prefetchable memory. The inbound DMA mapping supports only two ranges and specific power-of-two sizes. This local source snapshot contains duplicated text fragments in a few statements, so build validation is particularly important.

## Test/build signals
Build signals include `builtin_platform_driver(v3_pci_driver)` and the OF match table. Runtime signals include successful clock enablement, optional Integrator initialization log, error IRQ logs for PCI status and local-bus abort/parity events, validation errors for bad window sizes, and successful bus enumeration after `pci_host_probe()`.
