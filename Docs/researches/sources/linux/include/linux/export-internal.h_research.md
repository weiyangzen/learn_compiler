# Research: sources/linux/include/linux/export-internal.h

## Purpose
Provides low-level assembler macros used by modpost-generated C files to create kernel symbol table, CRC, and flag sections.

## Important APIs/Data Structures
Macros select symbol reference encoding through `__KSYM_ALIGN` and `__KSYM_REF()`, supporting PREL32 relocations, 64-bit absolute references, or 32-bit references. `__KSYMTAB()` emits symbol name, namespace, and `kernel_symbol` entries. `KSYM_FUNC()`, `KSYMTAB_FUNC()`, `KSYMTAB_DATA()`, `SYMBOL_CRC()`, and `SYMBOL_FLAGS()` generate architecture-specific symbol records.

## Control Flow
Generated files expand these macros at compile time, emitting assembly sections such as `__ksymtab_strings`, `___ksymtab+<name>`, `___kcrctab+<sym>`, and `___kflagstab+<sym>`. There is no runtime code path in the header.

## Dependencies
Includes compiler and types headers; behavior depends on relocation, 64-bit, and PA-RISC config symbols.

## Integration Points
Integrates modpost output, module loader symbol resolution, namespace metadata, modversion CRCs, and exported symbol flags.

## Risks
This header warns not to include it explicitly. Section naming, alignment, and relative relocation math must match module loader expectations. PA-RISC function descriptors require `P%name`.

## Test/Build Signals
Signals include module builds with exported symbols, modversions CRC sections, namespace checks, PREL32 relocation builds, and module loading resolution tests.
