# Research: sources/linux/drivers/mtd/maps/pcmciamtd.c

## Purpose
`pcmciamtd.c` maps PCMCIA linear memory cards as MTD flash, RAM, or ROM devices, using CIS data and module parameters to infer size, width, VPP, and memory type.

## Important APIs/Data Structures
`struct pcmciamtd_dev` stores the PCMCIA device, mapped window, current card offset, `map_info`, detected `mtd_info`, VPP, and name. Module parameters include `bankwidth`, `mem_speed`, `force_size`, `vpp`, `setvpp`, and `mem_type`. The driver supplies both remapping and direct map operations.

## Control Flow
Probe allocates device state and calls `pcmciamtd_config()`. Configuration reads CIS tuples, chooses size/width/name, requests the largest possible PCMCIA memory window, ioremaps it, enables the card, probes as RAM/ROM or JEDEC/CFI flash, optionally switches to direct operations if the entire MTD fits in the window, and registers the MTD. Detach unregisters, destroys, releases PCMCIA resources, and frees state.

## Dependencies
The file depends on PCMCIA core APIs, CIS tuple parsing, MTD map/chip probes, MMIO helpers, and optional anonymous-card matching from Kconfig.

## Integration Points
It registers a `pcmcia_driver` named `pcmciamtd` with a large ID table. MTD operations access the card through PCMCIA memory windows and optional VPP fixups.

## Risks
Module parameters can force unsafe VPP or wrong memory type/size. Window remapping must handle card removal and partial reads/writes correctly. Suspend/resume handlers are placeholders.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PCMCIA`. Runtime logs include CIS details, window allocation attempts, probe names, MTD registration, and removal messages.
