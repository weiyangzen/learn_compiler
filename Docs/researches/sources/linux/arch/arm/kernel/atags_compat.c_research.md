# Research: sources/linux/arch/arm/kernel/atags_compat.c

## Purpose
Converts the deprecated ARM `param_struct` boot format into a standard ATAG list so newer setup code can parse legacy bootloader inputs.

## Important APIs/Data Structures
Defines `struct param_struct` with legacy boot fields, `memtag()` for emitting `ATAG_MEM`, `build_tag_list()`, and public `convert_to_tag_list()`. Uses `struct tag` and ATAG payload unions from `asm/setup.h`.

## Control Flow
`convert_to_tag_list()` casts the incoming buffer to `param_struct` and writes a new tag list into the embedded `u2` area. `build_tag_list()` validates page size, emits core, ramdisk, initrd, serial, revision, memory, optional machine-specific tags, command line, and terminator, then `memmove()`s the new list back over the old parameter block.

## Dependencies
Depends on ATAG definitions, `PAGE_SIZE`, `PHYS_OFFSET`, machine helper predicates such as `machine_is_riscpc()`/`machine_is_ebsa285()`, and Kconfig-specific legacy platform branches.

## Integration Points
Called from `setup_machine_tags()` when the boot payload does not begin with `ATAG_CORE`. Produces data later consumed by `atags_parse.c` and `/proc/atags` export code.

## Risks
This is compatibility code with many old platform quirks. Incorrect legacy field interpretation corrupts memory sizing, initrd placement, or command-line transfer very early in boot. The final `memmove()` assumes the replacement list fits the original buffer.

## Test/Build Signals
Boot-time warnings report bad page size or platform-specific invalid parameter patterns. Runtime success is visible when legacy bootloaders still produce parseable ATAGs.
