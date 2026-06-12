# Research: sources/linux/tools/include/tools/dis-asm-compat.h

## Purpose

`dis-asm-compat.h` hides binutils `dis-asm.h` API differences for Linux tools.

## Important APIs and Data Structures

Important definitions are fallback `enum disassembler_style`, `fprintf_styled_ftype`, `fprintf_styled()`, and `init_disassemble_info_compat()`.

## Control Flow

`fprintf_styled()` ignores the style argument and forwards formatting to `vfprintf()`. `init_disassemble_info_compat()` calls the newer four-argument `init_disassemble_info()` when `DISASM_INIT_STYLED` is available, otherwise it drops the styled callback and calls the older three-argument form.

## Dependencies

The header includes `<stdio.h>` and `<dis-asm.h>`, relying on binutils-provided `struct disassemble_info` and callback typedefs.

## Integration Points

Perf and other Linux tools that disassemble instructions can use this wrapper to build against multiple binutils versions.

## Risks

The compatibility layer must track binutils API changes. The fallback style enum is only a placeholder and does not preserve rich styling behavior on older libraries.

## Test and Build Signals

Signals include building tools against old and new binutils versions, disassembly smoke tests, and compile checks for both `DISASM_INIT_STYLED` branches.
