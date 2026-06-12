# Research: sources/linux/drivers/ata/pata_radisys.c
## Purpose
This file supports the Radisys R82600 controller, a single-channel PIIX-like ATA device with limited timing features but UDMA33/66 support. The driver exists because the hardware resembles early PIIX parts closely enough to reuse the model but not closely enough to share the exact register programming.

## Important APIs/Data Structures
The main callbacks are `radisys_set_piomode()`, `radisys_set_dmamode()`, `radisys_qc_issue()`, and `radisys_init_one()`. As in `pata_oldpiix`, `ap->private_data` remembers which device's timings are currently programmed into the shared channel registers.

## Control Flow
Probe constructs a single-port BMDMA host and hands it to `ata_pci_bmdma_init_one()`. On mode changes the PIO and DMA callbacks rewrite the controller's PCI timing and UDMA-enable registers, and `radisys_qc_issue()` retunes the port when the queued command targets a different device, with a special case that treats UDMA timing as effectively unshared.

## Dependencies
The file depends on PCI config-space access, libata BMDMA helpers, and standard libata PCI power-management support. Cable handling is left as `ata_cable_unknown`, so device timing negotiation is not constrained by any explicit cable-detect logic here.

## Integration Points
The driver claims one Radisys PCI device ID and plugs into libata like a normal PCI BMDMA controller. Its separation from the Intel path is purely about hardware programming differences, not about a different external interface to libata.

## Risks
Like the early PIIX driver, this file depends on per-command retuning because not all timing state is isolated per device. The special-case logic that avoids retiming UDMA commands on every issue is subtle and assumes the shared-versus-unshared timing split is understood correctly for all transfer modes.

## Test/Build Signals
Runtime validation is mainly whether mixed master/slave setups behave correctly and whether UDMA4/2 negotiation succeeds without regressions, since the file adds little extra tracing. Build integration is standard PCI driver registration with the usual libata suspend and resume helpers.
