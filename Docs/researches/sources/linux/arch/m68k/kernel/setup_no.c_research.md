# Research: sources/linux/arch/m68k/kernel/setup_no.c

## Purpose
This file implements architecture setup for no-MMU/uClinux m68k targets such as classic embedded 68000 and ColdFire boards.

## Important APIs/data structures
Important globals are `memory_start`, `memory_end`, `command_line`, `mach_sched_init`, `mach_reset`, and `mach_halt`. Key functions are `setup_arch()`, `show_cpuinfo()`, and the `cpuinfo_op` seq-operations helpers.

## Control flow
`setup_arch()` computes RAM bounds from linker symbols, initializes the initial `mm` layout, lets `config_BSP()` populate board-specific state and the command line, optionally overrides with `CONFIG_BOOTPARAM_STRING`, merges U-Boot arguments, logs platform banners, populates memblock with RAM and reserved regions, records boot command lines, computes low PFN bounds, reserves initrd if valid, and calls `paging_init()`. The rest of the file backs `/proc/cpuinfo` generation for a flat-memory no-MMU system.

## Dependencies
It depends on linker symbols like `_ramstart`, `_ramend`, `_rambase`, `_stext`, `_etext`, `_edata`, and on board support via `config_BSP()`. It also uses memblock, initrd, root-device, and RTC headers.

## Integration points
`setup.c` includes this file when `CONFIG_MMU` is off. `uboot.c` contributes command-line/initrd parsing. Machine reboot/halt hooks are later consumed by `process.c` and time setup uses `mach_sched_init`.

## Risks
This path assumes a flat memory model and correct linker-provided RAM bounds. If the BSP reports wrong memory or command-line state, the no-MMU kernel has little protection against overlap or corruption.

## Test/build signals
Runtime signals are successful early boot on uClinux boards, accurate memory reservation logs, and sensible `/proc/cpuinfo` output. Build coverage varies with legacy board configs and optional initrd/U-Boot support.
