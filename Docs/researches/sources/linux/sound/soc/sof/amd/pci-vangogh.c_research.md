# Research: sources/linux/sound/soc/sof/amd/pci-vangogh.c

## Purpose
Provides the PCI entry point and SOF descriptor for AMD Vangogh ACP devices.

## Important APIs/Data Structures
`vangogh_chip_info` names the chip, sets ACP5X power/status, interrupt, SRAM PTE, semaphore, and probe register offsets. `vangogh_desc` supplies Vangogh machine table, IPC3 firmware `sof-vangogh.ri`, topology path, nocodec topology, and Vangogh ops.

## Control Flow
Probe accepts only PCI revision `ACP_VANGOGH_PCI_ID`, checks AMD machine config, then calls `sof_pci_probe()`. Remove delegates to `sof_pci_remove()`.

## Dependencies
Depends on SOF PCI helpers, AMD machine config, ASoC ACPI machine tables, and common ACP exports.

## Integration Points
Paired with `vangogh.c`, which can override firmware loading and post-run delay through DMI quirks.

## Risks
Vangogh-specific signed firmware and PSP fencing quirks rely on descriptor `.name` and DMI matching. Generic PCI ID matching requires strict revision gating.

## Test/Build Signals
Built as `snd-sof-amd-vangogh`; expected successful bind only on revision `0x50` with SOF-enabled AMD config.
