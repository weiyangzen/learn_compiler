# Research: sources/linux/arch/mips/ath79/prom.c

## Purpose
This file implements ath79 PROM initialization, primarily by importing firmware command-line data and optionally discovering an initrd location from firmware environment variables.

## Important APIs/Data Structures
- `prom_init()` is the single boot hook.
- `fw_init_cmdline()` populates the kernel command line.
- Under `CONFIG_BLK_DEV_INITRD`, `fw_getenvl("initrd_start")` and `fw_getenvl("initrd_size")` populate `initrd_start` and `initrd_end`.

## Control Flow
`prom_init()` initializes firmware command-line handling first. If initrd support is enabled, it then reads the firmware environment for initrd start and size, converts the start to KSEG0, and publishes the resulting range to the generic initrd variables.

## Dependencies
- MIPS firmware helper layer from `<asm/fw/fw.h>`.
- Generic bootinfo and initrd support.

## Integration Points
This is the main bridge between bootloader-provided ath79 firmware state and the generic kernel boot flow before the device tree and later setup code take over.

## Risks
- It trusts firmware-provided initrd addresses; invalid environment values could point at unusable memory.

## Test/Build Signals
- Correct command-line import and optional initrd detection are the primary runtime signals.
