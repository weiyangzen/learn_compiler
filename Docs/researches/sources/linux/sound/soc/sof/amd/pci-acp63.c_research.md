# Research: sources/linux/sound/soc/sof/amd/pci-acp63.c

## Purpose
Provides the PCI entry point and SOF descriptor for AMD ACP6.3 platforms.

## Important APIs/Data Structures
`acp63_chip_info` fills ACP6X register bases, error/status offsets, SRAM PTE offset, semaphore, fusion DSP runstall, probe register, SoundWire link count/address, and register range. `acp63_desc` provides machine tables, firmware/topology defaults, IPC3 support, and ops pointers.

## Control Flow
Probe rejects non-ACP63 revisions, asks `snd_amd_acp_find_config()` whether SOF should bind, then calls `sof_pci_probe()`. Remove delegates to `sof_pci_remove()`.

## Dependencies
Depends on PCI, SOF PCI device helpers, AMD machine config, ASoC ACPI machine tables, and ACP common namespace exports.

## Integration Points
Matches `ACP_PCI_DEV_ID` for AMD devices and feeds the descriptor through PCI `driver_data`.

## Risks
The generic PCI device ID requires strict revision filtering. Machine config flags must prevent binding when another AMD audio stack owns the device.

## Test/Build Signals
Built as `snd-sof-amd-acp63`; runtime probe requires revision `0x63` and `FLAG_AMD_SOF` or `FLAG_AMD_SOF_ONLY_DMIC`.
