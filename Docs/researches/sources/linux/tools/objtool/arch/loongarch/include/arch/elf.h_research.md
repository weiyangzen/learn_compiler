# Research: sources/linux/tools/objtool/arch/loongarch/include/arch/elf.h

## Purpose

`elf.h` maps generic objtool relocation categories onto LoongArch ELF relocation constants. This allows shared objtool code to ask for "absolute", "data", or "text" relocation types without hard-coding LoongArch names.

## Important APIs and Data Structures

- `R_NONE` maps to `R_LARCH_NONE`.
- `R_ABS64`, `R_ABS32`, `R_DATA32`, `R_DATA64`, `R_TEXT32`, and `R_TEXT64` map to LoongArch absolute, relative, and PC-relative relocation forms.
- The macros are used by generic ELF mutation and validation helpers.

## Control Flow

The header has no runtime flow. It influences compile-time selection of relocation types in generic functions such as relocation creation, absolute-reference checks, and text/data relocation initialization.

## Dependencies

The constants come from the system/kernel ELF relocation definitions for LoongArch. Users also depend on `elf.c` and architecture decode code interpreting addends consistently with these relocation categories.

## Integration Points

Generic `elf_text_rela_type()`, `elf_data_rela_type()`, and weak `arch_absolute_reloc()` style paths use these aliases. `arch/loongarch/decode.c` has architecture-specific relocation sizing and jump-table offset handling that complements the aliases.

## Risks

Incorrect aliases can make objtool write wrong relocation types into generated sections such as ORC IP tables or call-site metadata. PC-relative and absolute forms are especially sensitive because jump-table offset arithmetic differs by type.

## Test and Build Signals

Build signals include successful compilation with LoongArch relocation constants available. Runtime/build-output signals include valid generated `.rela.*` metadata, no linker complaints about unsupported relocation types, and correct objtool handling of 32-bit versus 64-bit LoongArch relocation entries.
