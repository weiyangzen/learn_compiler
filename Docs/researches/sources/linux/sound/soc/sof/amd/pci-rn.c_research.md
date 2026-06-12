# Research: sources/linux/sound/soc/sof/amd/pci-rn.c

## Purpose
Provides the PCI entry point and SOF descriptor for AMD Renoir ACP devices.

## Important APIs/Data Structures
`renoir_chip_info` defines ACP3X register offsets, SRAM PTE base, semaphore, clock mux, probe register, and error status. `renoir_desc` selects Renoir machine tables, ACPI target states, IPC3 firmware `sof-rn.ri`, topology defaults, nocodec topology, and Renoir ops.

## Control Flow
Probe checks PCI revision `ACP_RN_PCI_ID`, validates AMD audio configuration, and delegates to `sof_pci_probe()`. Remove calls `sof_pci_remove()`.

## Dependencies
Depends on PCI, SOF PCI PM, AMD machine config, and ACP common module exports.

## Integration Points
Works with `renoir.c` as `snd-sof-amd-renoir`.

## Risks
Renoir has generation-specific clock mux and PSP SHA handling in common code, so an incorrect revision or descriptor value affects firmware validation and boot.

## Test/Build Signals
Expected firmware path is `amd/sof/sof-rn.ri`; successful bind depends on machine config selecting SOF.
