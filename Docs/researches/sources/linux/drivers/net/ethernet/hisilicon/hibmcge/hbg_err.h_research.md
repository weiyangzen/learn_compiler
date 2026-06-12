# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.h

## Purpose
Declares HIBMCGE reset, rebuild, error reset, and PCI error-handler installation functions.

## Important APIs/Data Structures
Exports `hbg_set_pci_err_handler`, `hbg_reset`, `hbg_rebuild`, and `hbg_err_reset`.

## Control Flow
No executable flow. It defines which reset services are available to main lifecycle code, IRQ/service code, ethtool reset handling, and PCI driver setup.

## Dependencies
Requires `struct pci_driver` and `struct hbg_priv` declarations from included kernel/common headers in users.

## Integration Points
Included by `hbg_main.c`, `hbg_irq.c`, and `hbg_ethtool.c` to schedule or invoke reset paths.

## Risks
This is a small API boundary, but incorrect declarations would break reset integration or PCI error recovery linkage.

## Test/Build Signals
HIBMCGE link success and working ethtool/PCI reset paths are the relevant signals.
