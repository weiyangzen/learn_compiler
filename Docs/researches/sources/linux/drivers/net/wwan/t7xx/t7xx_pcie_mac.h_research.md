# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_pcie_mac.h

## Purpose
This header exposes PCIe MAC register helpers and the `IREG_BASE` accessor macro used throughout the t7xx PCI and modem stack.

## Important APIs/data structures
`IREG_BASE(t7xx_dev)` maps to `base_addr.pcie_mac_ireg_base`. Prototypes cover interrupt global enable/disable, ATR initialization, per-interrupt clear/set, interrupt status clear, and MSI-X configuration.

## Control flow
The header itself has no implementation. Callers use these helpers during PCI probe, reprobe, PM resume, MHCCIF interrupt handling, and RGU interrupt setup.

## Dependencies
It includes the PCI context and register definitions, tying all helpers to `struct t7xx_pci_dev` and `enum t7xx_int`.

## Integration points
`t7xx_pci.c` uses all major helpers for init and PM. `t7xx_mhccif.c` and `t7xx_modem_ops.c` use interrupt mask/status helpers to manage MHCCIF and RGU signaling.

## Risks
The macro exposes a mutable lvalue used during BAR mapping. Misuse before probe mapping or after remove would dereference invalid MMIO. Prototype drift would affect many t7xx files.

## Test/build signals
Compilation validates callers. Runtime signals include successful interrupt setup, ATR access to device registers, and clean reinitialization after resume/reprobe.
