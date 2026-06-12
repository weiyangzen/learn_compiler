# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_pcie_mac.c

## Purpose
This file programs low-level t7xx PCIe MAC facilities: address translation regions (ATR), global interrupt enable/disable, per-interrupt mask set/clear, interrupt status clear, and MSI-X count configuration.

## Important APIs/data structures
Public APIs are `t7xx_pcie_mac_atr_init`, `t7xx_pcie_mac_interrupts_en`, `t7xx_pcie_mac_interrupts_dis`, `t7xx_pcie_mac_clear_int`, `t7xx_pcie_mac_set_int`, `t7xx_pcie_mac_clear_int_status`, and `t7xx_pcie_set_mac_msix_cfg`. The local `struct t7xx_atr_config` describes ATR source address, translated address, size, source port, table, destination ID, and transparent mode.

## Control flow
ATR init disables all ATR tables, configures RC-to-device register access through BAR 2, records the device register translation base, then configures transparent endpoint DMA access for AXIS ports. Interrupt helpers update MAC registers to globally disable/enable host interrupts or clear/set individual interrupt mask bits. MSI-X config writes a hardware encoding derived from the vector count.

## Dependencies
It depends on PCI resource APIs, MMIO 64-bit lo/hi accessors, bit helpers, and register definitions from `t7xx_reg.h`. It operates on `struct t7xx_pci_dev` from `t7xx_pci.h`.

## Integration points
PCI probe and reprobe call ATR and interrupt reinit. MHCCIF, modem RGU, and PCI PM paths use per-interrupt mask/status helpers. `t7xx_pci.c` calls `t7xx_pcie_set_mac_msix_cfg` after allocating vectors.

## Risks
ATR size/alignment validation is critical; a bad translation window makes all downstream register access invalid. Transparent DMA configuration is hardware-specific. Interrupt mask polarity is easy to invert because helper names abstract set/clear registers.

## Test/build signals
Signals include successful BAR translation, readable downstream registers after ATR init, MSI-X delivery for MHCCIF/RGU/DPMAIF/CLDMA interrupts, and no lost interrupts after suspend/resume reinitialization.
