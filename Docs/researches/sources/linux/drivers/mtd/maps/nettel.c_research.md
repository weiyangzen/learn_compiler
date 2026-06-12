# Research: sources/linux/drivers/mtd/maps/nettel.c

## Purpose
`nettel.c` maps flash devices on NETtel/SecureEdge/SnapGear x86 boards using AMD SC520 PAR registers, supporting AMD boot flash and optional Intel CFI flash layouts.

## Important APIs/Data Structures
The file defines SC520 PAR macros, `nettel_amd_map`, optional `nettel_intel_map`, AMD and Intel partition tables, global MTD pointers, and an optional reboot notifier that returns Intel flash to read mode.

## Control Flow
Init maps the MMCR page, sets CPU clock, programs PAR windows, probes a small AMD boot flash first, then, when Intel CFI support is enabled, determines Intel boot or secondary flash layout, probes one Intel flash to size it, remaps and reprobes combined Intel chips, adjusts partitions, registers Intel and AMD MTDs, and installs a reboot notifier. Cleanup unregisters notifier and MTDs, destroys maps, and unmaps MMCR and flash windows.

## Dependencies
The driver depends on SC520 memory-mapped control registers, x86 I/O memory, JEDEC probing for AMD flash, optional CFI Intel extended command support, MTD partitions, and reboot notifier APIs.

## Integration Points
It integrates board-specific window programming with generic MTD chip probes. The reboot notifier calls CFI commands directly to leave Intel flash in read mode.

## Risks
PAR reprogramming can conflict with existing mappings if detection is wrong. Error paths are complex and conditional on `CONFIG_MTD_CFI_INTELEXT`. Partition offsets are adjusted at runtime and protect BIOS/config regions only by convention.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_NETtel` with optional Intel CFI behavior. Runtime logs identify AMD and Intel flash sizes and report MMCR/ioremap/probe failures.
