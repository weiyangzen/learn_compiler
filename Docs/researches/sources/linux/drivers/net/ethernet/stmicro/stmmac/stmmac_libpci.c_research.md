# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_libpci.c

## Purpose
This file provides shared PCI suspend/resume helpers for STMMAC PCI-based drivers. It saves/restores PCI state, disables/enables the device, manages wake from D3, restores D0 power state, and sets bus mastering on resume.

## Important APIs/Data Structures
- `stmmac_pci_plat_suspend()` is exported for platform suspend hooks.
- `stmmac_pci_plat_resume()` is exported for platform resume hooks.
- Both functions accept a generic `struct device *` and convert it to `struct pci_dev`.

## Control Flow
- Suspend saves PCI config state, disables the PCI device, and enables wake from D3.
- Resume restores PCI config state, requests D0, enables the PCI device, and sets it as bus master.
- Each helper returns the first PCI API error where applicable.

## Dependencies
- Includes Linux device and PCI headers plus `stmmac_libpci.h`.
- Uses `EXPORT_SYMBOL_GPL` so other STMMAC PCI modules can link these helpers.
- Module metadata declares description, author, and GPL license.

## Integration Points
- PCI glue drivers can install these helpers in `plat_stmmacenet_data` suspend/resume hooks.
- They complement the generic `stmmac_suspend()`/`stmmac_resume()` driver lifecycle declared in `stmmac.h`.

## Risks
- The helpers assume the passed device is a PCI device.
- They do not handle BAR remapping or STMMAC-specific hardware state; callers must pair them with the main driver suspend/resume flow.
- Wake-from-D3 behavior may need platform-specific policy beyond this generic helper.

## Test/Build Signals
- Build should produce exported GPL symbols for PCI STMMAC modules.
- Runtime validation includes system suspend/resume on PCI STMMAC devices, wake behavior, and confirming bus mastering is restored before traffic resumes.
