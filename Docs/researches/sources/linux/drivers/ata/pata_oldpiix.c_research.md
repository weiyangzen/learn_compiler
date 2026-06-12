# Research: sources/linux/drivers/ata/pata_oldpiix.c
## Purpose
This driver supports the earliest Intel PIIX ATA controllers, which do not have later PIIX conveniences such as separate slave timing registers. It exists to retune the channel dynamically as commands switch between master and slave devices.

## Important APIs/Data Structures
Key callbacks are `oldpiix_pre_reset()`, `oldpiix_set_piomode()`, `oldpiix_set_dmamode()`, and `oldpiix_qc_issue()`. The file uses `ap->private_data` to remember which `ata_device` currently has timing programmed into the shared channel registers.

## Control Flow
Probe hands a single `ata_port_info` template to `ata_pci_bmdma_init_one()`. During runtime, libata calls the PIO or MWDMA setup callbacks to program PCI timing registers, and `oldpiix_qc_issue()` checks whether the queued command targets a different device than the one last programmed; if it does, the driver rewrites timings before delegating to `ata_bmdma_qc_issue()`.

## Dependencies
The implementation relies on PCI config-space reads and writes, libata BMDMA helpers, and the generic `ata_sff_prereset()` flow. Cable handling is fixed to `ata_cable_40wire`, reflecting the age and capability of the controller.

## Integration Points
The PCI ID table only claims Intel device `0x1230`, and suspend/resume are delegated to the standard libata PCI power-management helpers. The driver plugs into libata as a normal BMDMA-capable PCI host with one timing-sharing quirk.

## Risks
Because master and slave timings are effectively shared, correctness depends on the per-command retuning path running before every cross-device access. The design also treats `ap->private_data` as mutable controller state, so unexpected ordering changes in libata would directly affect hardware timing selection.

## Test/Build Signals
`ata_print_version_once()` provides a clear runtime version signal, and the build wiring is ordinary `module_pci_driver()` registration. Successful behavior is mostly visible through stable command execution on mixed master/slave setups, since there are no extra debug prints in the hot path.
