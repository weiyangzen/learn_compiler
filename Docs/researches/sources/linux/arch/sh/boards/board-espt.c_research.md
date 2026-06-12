# Research: sources/linux/arch/sh/boards/board-espt.c

## Purpose
Provides board support for the ESPT-GIGA platform by declaring its NOR flash layout and SH7763
Gigabit Ethernet resources.

## Important APIs/Data Structures
Important items are the flash partition table and `physmap-flash` device, the `sh_eth_resources`
array for memory, TSU, and IRQ windows, the `sh7763_eth_pdata`, and `espt_devices_setup()`.

## Control Flow
The runtime path is very simple: a `device_initcall()` publishes the flash and Ethernet platform
devices, and the machine vector only names the board. There are no special setup or IRQ callbacks in
this file.

## Dependencies
Depends on physmap flash, SH Ethernet platform support, platform-device registration, and SH event-
to-IRQ translation. The Ethernet resource block assumes `eth1` plus a shared TSU window.

## Integration Points
Integration is with generic flash and network drivers that can probe directly from the platform
resources. This file’s main job is to express the board’s fixed wiring in a way the SH port
understands.

## Risks
The main risks are stale hardcoded addresses and the assumption that the selected Ethernet MAC
instance and PHY interface remain fixed. Since the file has almost no active setup logic, failures
surface only as missing probes.

## Test/Build Signals
Build signals are the `device_initcall()` and `mv_espt` machine vector. No dedicated tests exist
inside the file.
