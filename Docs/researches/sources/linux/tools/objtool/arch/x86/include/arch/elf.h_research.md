# Research: sources/linux/tools/objtool/arch/x86/include/arch/elf.h

## Purpose

`elf.h` maps generic objtool relocation categories to x86-64 relocation constants. These aliases let shared ELF-writing code create architecture-correct metadata relocations.

## Important APIs and Data Structures

- `R_NONE` maps to `R_X86_64_NONE`.
- `R_ABS64` and `R_ABS32` map to absolute x86-64 relocation forms.
- `R_DATA32`, `R_DATA64`, `R_TEXT32`, and `R_TEXT64` map to PC-relative x86-64 relocation forms.

## Control Flow

There is no executable control flow. The macros control compile-time relocation selection in generic helpers.

## Dependencies

The constants come from ELF x86-64 relocation definitions. They are used alongside x86-specific addend and relocation-size helpers in `arch/x86/decode.c`.

## Integration Points

Generic `elf.c` uses these aliases when initializing relocations for generated sections such as ORC IP tables, call-site tables, and other objtool metadata. Generic absolute-reference checks also use the absolute aliases unless overridden.

## Risks

Incorrect aliases can corrupt generated relocation sections or invert absolute versus PC-relative semantics. `R_TEXT32` and `R_DATA32` use `R_X86_64_PC32`, so addend handling must remain consistent with x86 PC-relative relocation rules.

## Test and Build Signals

Signals include successful x86 objtool metadata generation, correct linker consumption of `.rela.*` sections, and no false `--noabs` reports for PC-relative metadata.
