# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson.c

## Purpose
This file is the PCI glue driver for Loongson GMAC/GNET devices backed by Synopsys DWMAC IP. It allocates stmmac platform data without DT-only helpers, adapts Loongson-specific DMA interrupt layout, supports ACPI or OF configuration, configures optional multi-channel MSI, and corrects hardware quirks such as long DMA reset and GNET speed renegotiation.

## Important APIs/data structures
`struct loongson_data` carries detected custom hardware id, multichannel capability, and device pointer. `struct stmmac_pci_info` selects device-specific setup functions for GMAC and GNET PCI ids. Important helpers include `loongson_default_data()`, `loongson_gmac_data()`, `loongson_gnet_data()`, `loongson_dwmac_setup()`, `loongson_dwmac_dma_init_channel()`, `loongson_dwmac_dma_interrupt()`, `loongson_dwmac_msi_config()`, and `loongson_dwmac_fix_reset()`.

## Control flow
`loongson_dwmac_probe()` allocates `plat_stmmacenet_data`, MDIO data, and Loongson private state, enables the PCI device, maps BAR0, installs stmmac callbacks, reads the custom GMAC version id, and runs the PCI-id setup routine. It computes FIFO sizes from queue counts, then configures interrupts and PHY mode from either OF (`loongson_dwmac_dt_config()`) or ACPI (`loongson_dwmac_acpi_config()`). If the device is multichannel it attempts MSI vector allocation, but falls back to the common MAC IRQ if allocation fails. Finally it calls `stmmac_dvr_probe()`.

## Dependencies
The driver depends on PCI core APIs, stmmac PCI suspend/resume helpers, DWMAC1000/DMA register definitions, OF IRQ and MDIO helpers for DT systems, and ACPI/legacy PCI IRQ for non-DT systems. It uses Loongson PCI device ids for GMAC1, GMAC2, and GNET.

## Integration points
The file plugs into stmmac through `mac_setup`, `fix_soc_reset`, PCI suspend/resume hooks, platform DMA settings, queue counts, link capability setup, MSI resource assignment, and optional OF MDIO node ownership. For multichannel hardware it replaces the DMA ops selected by the generic DWMAC1000 path so the core can interpret Loongson interrupt status bits.

## Risks
Custom DMA status and interrupt masks must remain synchronized with hardware channel layout; mistakes can lose RX/TX events or misclassify fatal bus errors. `loongson_dwmac_msi_config()` failures are ignored intentionally for fallback, so testing must confirm common IRQ still works. OF cleanup must release the MDIO node on all failure paths. The speed workaround for GNET restarts autonegotiation when switching to 1 Gbps and depends on a live PHY device.

## Test/build signals
Build coverage requires `stmmac_libpci`, DWMAC1000, PCI, and OF IRQ helpers. Runtime validation should cover GMAC and GNET PCI ids, multichannel custom ids `0x10` and `0x12`, MSI and fallback IRQ paths, DT and ACPI configuration, DMA reset timing up to two seconds, and GNET link transitions from low speed to 1 Gbps.
