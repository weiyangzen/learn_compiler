# Research: sources/linux/arch/x86/boot/compressed/cmdline.c

## Purpose
This file adapts the generic early boot command-line parser for the compressed-kernel environment, where command-line pointers may extend above 32 bits and segmented real-mode helpers are unavailable.

## Important APIs/Data Structures
- It directly includes `../cmdline.c` after redefining `set_fs()` and `rdfs8()` semantics for a flat-address compressed environment.
- Exported helpers: `unsigned long get_cmd_line_ptr(void)`, `int cmdline_find_option(...)`, and `int cmdline_find_option_bool(...)`.
- Global state: local `fs` used as a shifted segment base for the included parser code.

## Control Flow
- The file defines a compressed-environment version of the minimal memory-access API required by `../cmdline.c`.
- It then includes the shared parser implementation.
- `get_cmd_line_ptr()` reconstructs the full command-line pointer from `hdr.cmd_line_ptr` and `ext_cmd_line_ptr`.
- The wrapper functions pass that pointer into the included parser helpers.

## Dependencies
- Depends on `misc.h` and `<asm/bootparam.h>`.
- Reuses the real parser implementation from `arch/x86/boot/cmdline.c`.

## Integration Points
- `kaslr.c` and `acpi.c` in the compressed boot path use these wrappers for option lookup.
- The file is selected into the decompressor object list unconditionally via the compressed Makefile.

## Risks
- Because this file includes another C file after redefining primitives, changes to the shared parser can have different consequences here than in the real-mode build.
- Pointer reconstruction using `ext_cmd_line_ptr` is essential on 64-bit boot paths; dropping it would truncate addresses silently.

## Test/Build Signals
- Build signal is successful inclusion of `../cmdline.c` in the compressed environment.
- Runtime validation comes from early options like `nokaslr`, `mem=`, `memmap=`, and ACPI-related parameters being honored during decompressor execution.
