# Research: sources/linux/arch/m68k/kernel/uboot.c

## Purpose
This file extracts command-line and initrd arguments from the calling convention used by U-Boot when entering an m68k kernel.

## Important APIs/data structures
Important functions are `parse_uboot_commandline()` and `process_uboot_commandline()`. It uses `_init_sp` as the saved startup stack pointer and interprets words on that stack as board info, initrd bounds, and command-line pointers.

## Control flow
`process_uboot_commandline()` appends a separating space to any existing kernel command line buffer, then calls `parse_uboot_commandline()`. The parser reads `_init_sp`, decodes command-line start/end pointers, copies the text if present, and optionally records `initrd_start`, `initrd_end`, and `ROOT_DEV = Root_RAM0` when a valid initrd range was supplied.

## Dependencies
It depends on `_init_sp` from early boot assembly, initrd/root-device globals, and generic string helpers.

## Integration points
Both `setup_mm.c` and `setup_no.c` call `process_uboot_commandline()` during architecture setup so bootloader-provided arguments augment or override built-in defaults.

## Risks
This path assumes U-Boot left the startup stack and pointed-to memory intact. If those values are stale or overlap later kernel writes, command-line or initrd parsing can silently pick up garbage.

## Test/build signals
Runtime signals are correct propagation of U-Boot bootargs and valid initrd detection. Build success depends on the early boot path exporting `_init_sp`.
