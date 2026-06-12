# Research: sources/linux/sound/soc/sof/amd/pci-rmb.c

## Purpose
Provides the PCI entry point and SOF descriptor for AMD Rembrandt ACP devices.

## Important APIs/Data Structures
`rembrandt_chip_info` provides ACP6X-style power/status, DSP interrupt, error, SRAM PTE, semaphore, fusion DSP, and probe register offsets. `rembrandt_desc` selects Rembrandt ACPI machines, IPC3 firmware `sof-rmb.ri`, topology defaults, nocodec topology, and Rembrandt ops.

## Control Flow
Probe filters for `ACP_RMB_PCI_ID`, validates `snd_amd_acp_find_config()` result, then calls `sof_pci_probe()`. Remove delegates to `sof_pci_remove()`.

## Dependencies
Depends on SOF PCI helpers, AMD machine config, ASoC ACPI tables, and AMD common namespace symbols.

## Integration Points
Built as the PCI half of `snd-sof-amd-rembrandt` with `rembrandt.c`.

## Risks
The driver lacks an explicit `.pm` assignment unlike several other AMD PCI wrappers in this subset, so PM behavior depends on SOF PCI defaults elsewhere.

## Test/Build Signals
Runtime probe requires PCI revision `0x6f` and AMD config flag `FLAG_AMD_SOF` or `FLAG_AMD_SOF_ONLY_DMIC`.
