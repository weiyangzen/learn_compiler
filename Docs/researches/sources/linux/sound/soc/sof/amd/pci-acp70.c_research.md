# Research: sources/linux/sound/soc/sof/amd/pci-acp70.c

## Purpose
Provides the PCI entry point and SOF descriptor for AMD ACP7.0, ACP7.1, and ACP7.2 platforms.

## Important APIs/Data Structures
`acp70_chip_info` describes ACP70 power, interrupt, error, PTE, semaphore, fusion DSP, probe, SoundWire, and register range settings. `acp70_desc` supplies ACP70 ACPI machine tables, IPC3 defaults, firmware `sof-acp_7_0.ri`, topology path, nocodec topology, and ops.

## Control Flow
Probe accepts PCI revisions `ACP70_PCI_ID`, `ACP71_PCI_ID`, or `ACP72_PCI_ID`, validates AMD machine config, then delegates to `sof_pci_probe()`. Remove calls `sof_pci_remove()`.

## Dependencies
Depends on PCI, SOF PCI PM helpers, AMD machine config, ACP common ops, and optional SoundWire machine tables.

## Integration Points
The descriptor is passed through `driver_data` for the common SOF PCI layer.

## Risks
All three revisions share one descriptor; revision-specific register differences must be handled in common ACP code via `pci_rev`.

## Test/Build Signals
Built as `snd-sof-amd-acp70`. Runtime proof is successful binding only on accepted revisions and selected SOF machine configuration.
