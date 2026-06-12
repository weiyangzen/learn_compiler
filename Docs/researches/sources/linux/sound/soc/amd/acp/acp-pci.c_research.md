# Research: sources/linux/sound/soc/amd/acp/acp-pci.c

## Purpose
This file is the generic PCI parent driver for AMD ACP legacy audio. It owns PCI enablement, BAR mapping, revision-based resource selection, hardware initialization, IRQ forwarding, child platform-device creation, machine selection, and power management.

## Important APIs/Data Structures
The main entry points are `acp_pci_probe()`, `acp_pci_remove()`, `snd_acp_suspend()`, and `snd_acp_resume()`. `irq_handler()` dispatches to `chip->acp_hw_ops->irq`. `create_acp_platform_devs()` registers the generation-specific ACP platform device and optionally a `dmic-codec` platform device. The file fills `struct acp_chip_info` with revision, resources, hardware ops, ACPI machine table, BAR base, flags, and child platform-device pointers.

## Control Flow
Probe starts by asking `snd_amd_acp_find_config()` whether legacy ACP should bind. It enables the PCI device, requests regions, maps BAR0, selects behavior by PCI revision, initializes hardware ops, calls `acp_hw_init()`, requests the shared IRQ, checks BIOS-selected I2S/PDM configuration, and creates child platform devices when needed. If a child platform is created, it stores the child device as `chip->dev`, selects a machine, initializes stream-list locking, and enables runtime PM.

## Dependencies
It depends on PCI, platform-device, IRQ, runtime PM, `amd.h`, and `../mach-config.h`. It uses hardware ops supplied by generation files and ACPI machine arrays exported by match-table files.

## Integration Points
Generation platform drivers bind to names such as `acp_asoc_renoir`, `acp_asoc_rembrandt`, `acp_asoc_acp63`, and `acp_asoc_acp70`. Machine selection uses ACPI tables attached to `chip->machines`. PCM/PDM runtime code relies on the `chip` object and initialized stream list.

## Risks
Revision mapping is a hard gate; unsupported revisions return `-EINVAL`. Incorrect BIOS config detection can skip child creation entirely. Error unwinding must preserve hardware deinit and PCI region release ordering. `chip->res` is only allocated for I2S/PDM cases, so later users must tolerate skipped platform creation.

## Test/Build Signals
Build requires `ACP_PCI_DEV_ID`, `check_acp_config()`, hardware ops init functions, and machine arrays to resolve. Runtime signals include successful PCI bind, IRQ request, platform-device registration, no ACP init/deinit errors, and correct autosuspend/resume behavior.
