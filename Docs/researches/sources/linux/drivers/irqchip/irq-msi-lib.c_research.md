# Research: sources/linux/drivers/irqchip/irq-msi-lib.c

## Purpose
This shared helper file centralizes common MSI parent-domain behavior for irqchip drivers. It initializes child MSI domain information according to parent capabilities and selects MSI-capable domains during irqdomain lookup.

## Important APIs/Data Structures
`msi_lib_init_dev_msi_info()` consumes `struct msi_parent_ops`, `struct msi_domain_info`, and the target `irq_chip`. `msi_lib_irq_domain_select()` uses a domain's `msi_parent_ops`, bus token, bus selection mask, and fwnode relationship to decide whether the domain matches a lookup.

## Control Flow
Initialization validates that the real parent has MSI parent ops, that bus tokens are consistent, and that the chip has `irq_write_msi_msg`. It adjusts required flags for PCI, device MSI, and wired-to-MSI domains, masks unsupported feature flags, enforces required flags, fills parent EOI/ACK callbacks when requested, sets a default MSI affinity callback when appropriate, and optionally forces PCI masking through the parent. Selection checks for parent ops, resolves the relevant fwnode, rejects nonzero fwspec parameter counts, matches pure parent-domain searches, and otherwise checks the parent's bus selection mask.

## Dependencies
It depends on Linux MSI core types and exported irqchip helpers. It is used by multiple irqchip MSI controllers in this file group, including Loongson PCH MSI, Layerscape SCFG MSI, Marvell GICP/ODMI/SEI, and others.

## Integration Points
Both functions are exported with `EXPORT_SYMBOL_GPL`, making them available to modular irqchip drivers. Parent ops structures typically reference these helpers through `.init_dev_msi_info` and irqdomain `.select`.

## Risks
The function is intentionally strict and uses `WARN_ON_ONCE()` for inconsistent domain stacking, missing callbacks, unsupported bus tokens, or bad flags. A parent driver with incorrect `bus_select_token`, `bus_select_mask`, or fwnode flag can prevent MSI domains from being discovered.

## Test/Build Signals
Signals include successful compilation of all MSI-parent users, correct selection for PCI/device/wired MSI domains, parent mask/eoi/ack callbacks being injected as requested, and no warning splats during MSI allocation.
