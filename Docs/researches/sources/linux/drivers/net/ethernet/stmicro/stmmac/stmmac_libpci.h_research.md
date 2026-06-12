# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_libpci.h

## Purpose
This header declares the shared STMMAC PCI platform suspend and resume helper functions.

## Important APIs/Data Structures
- `stmmac_pci_plat_suspend(struct device *dev, void *bsp_priv)` saves and disables PCI state for suspend.
- `stmmac_pci_plat_resume(struct device *dev, void *bsp_priv)` restores and reenables PCI state for resume.
- The `bsp_priv` argument keeps the prototype compatible with platform callback shapes, although the implementation does not use it.

## Control Flow
This file has no executable control flow. It supplies prototypes implemented in `stmmac_libpci.c`.

## Dependencies
- Requires `struct device` to be visible to users through included kernel headers in their translation unit.
- Used by PCI glue code and by the implementation file.

## Integration Points
- PCI STMMAC platform data can reference these functions as suspend/resume callbacks.
- The implementation exports the symbols for other modules.

## Risks
- The header does not include `<linux/device.h>` directly, so includers must already have a `struct device` declaration or include.
- These helpers are PCI-specific despite the generic `struct device *` signature.

## Test/Build Signals
- Build validation comes from any PCI STMMAC user including this header and linking against `stmmac_libpci.c`.
- Runtime validation is covered by PCI device suspend/resume flows.
