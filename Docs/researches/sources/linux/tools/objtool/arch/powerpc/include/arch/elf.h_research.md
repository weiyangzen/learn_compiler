# Research: sources/linux/tools/objtool/arch/powerpc/include/arch/elf.h

## Purpose

`elf.h` maps objtool's generic relocation names to PowerPC ELF relocation constants. It is the PowerPC specialization used when generic code creates or checks relocations.

## Important APIs and Data Structures

- `R_NONE` maps to `R_PPC_NONE`.
- `R_ABS64` and `R_ABS32` map to PowerPC absolute address relocations.
- `R_DATA32`, `R_DATA64`, `R_TEXT32`, and `R_TEXT64` map to PowerPC relative relocation types used by generated metadata.

## Control Flow

There is no runtime control flow. The macros are compile-time inputs to shared ELF and relocation helpers.

## Dependencies

The relocation constants must be supplied by the ELF headers available to the PowerPC objtool build. The definitions work together with `arch_reloc_size()` in `arch/powerpc/decode.c`.

## Integration Points

Generic `elf.c` uses these aliases when initializing text and data relocations. Generic absolute-relocation validation also depends on `R_ABS32` and `R_ABS64` unless an arch override is present.

## Risks

Wrong mappings can produce relocation sections the linker cannot consume or cause false absolute-reference diagnostics. The `R_TEXT64` alias uses a PowerPC 64 relocation family and must match the target object model expected by objtool.

## Test and Build Signals

Signals include successful creation of objtool-generated relocation sections, no linker errors from generated PowerPC metadata, and correct 4-byte/8-byte relocation sizing in `arch_reloc_size()`.
