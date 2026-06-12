# Research: sources/linux/arch/arm/kernel/atags_parse.c

## Purpose
Implements the main ARM ATAGS parser used during early boot to select the machine description, preserve boot arguments, and register memory and initrd information.

## Important APIs/Data Structures
Defines per-tag parsers such as `parse_tag_core`, `parse_tag_mem32`, `parse_tag_ramdisk`, `parse_tag_serialnr`, `parse_tag_revision`, and `parse_tag_cmdline`. Uses linker-built `struct tagtable`, `default_tags`, `default_command_line`, `struct tag`, and `struct machine_desc`.

## Control Flow
`setup_machine_tags()` locates a matching `machine_desc`, picks the ATAG source from `r2`, `atag_offset`, or built-in defaults, optionally converts old `param_struct` input, runs `mdesc->fixup`, optionally suppresses `ATAG_MEM` when memblock memory already exists, saves the raw tags, parses each tag through `parse_tags()`, and finally copies the resolved command line into `boot_command_line`.

## Dependencies
Relies on `arm_add_memory()`, `memblock_phys_mem_size()`, `ROOT_DEV`, `root_mountflags`, `system_serial_*`, `system_rev`, initrd globals, and the `__tagtable` linker section.

## Integration Points
Feeds early memory discovery, root device flags, initrd setup, machine-specific fixups, and `/proc/atags` persistence. Returns the chosen `machine_desc` to the wider architecture setup path.

## Risks
This is pre-MM and pre-driver code, so incorrect tag handling can mis-size RAM, drop command-line arguments, or choose the wrong machine. Unknown tags are ignored with warnings, which is tolerant but can hide platform integration errors.

## Test/Build Signals
Boot logs show machine selection, tag warnings, and command-line behavior. Successful parsing is indirectly confirmed by correct memory map, rootfs behavior, and initrd availability.
