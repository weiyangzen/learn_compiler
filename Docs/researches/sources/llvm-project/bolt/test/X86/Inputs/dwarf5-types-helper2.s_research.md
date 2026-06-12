# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-types-helper2.s

## Purpose
This file is a DWARF v5 type-unit fixture for BOLT tests involving monolithic debug info and type deduplication. It models `helper2.cpp`, defines `foo2()`, and emits two structure type units, `Foo2b` and `Foo3b`, in regular `.debug_info` COMDAT groups rather than split `.dwo` sections.

## Important APIs/Data Structures
The executable symbol is `_Z4foo2v`. The debug structures include two `DW_TAG_type_unit` contributions with distinct type signatures, a compile unit for `helper2.cpp`, declaration DIEs that reference the type units by `DW_AT_signature`, and string entries for `_Z4foo2v`, `foo2`, `Foo2b`, `Foo3b`, `int`, `char`, and structure members. The file also includes `.debug_abbrev`, `.debug_str_offsets`, `.debug_addr`, and `.debug_line`.

## Control Flow
`foo2` performs a standard frame setup, returns zero in `%eax`, and exits. The DWARF control flow is centered on the compile-unit DIE for `foo2`, with local variables `f` and `f2` referencing the type-unit declarations. Full type definitions live separately in COMDAT type-unit sections.

## Dependencies
The fixture depends on DWARF v5 type-unit encoding, COMDAT `.debug_info` sections, x86-64 ELF, and Clang-style string offset tables. It has no external runtime dependencies.

## Integration Points
BOLT tests use this file to validate type-unit preservation in non-split DWARF. It can be linked with split or monolithic type fixtures to detect regressions in CU rewriting, type signature handling, and debug-info section grouping.

## Risks
Type signatures, COMDAT keys, and `DW_FORM_ref_sig8` references must remain consistent. Changing a structure layout, member name order, or string-offset order without updating the encoded DIE references can invalidate the fixture. Because executable behavior is trivial, most failures appear only in debug-dump checks.

## Test/Build Signals
Expected signals are an object defining `_Z4foo2v`, two `.debug_info` COMDAT type units, one compile unit, and valid references to `Foo2b` and `Foo3b`. `llvm-dwarfdump --debug-info` should show both type signatures and the compile unit's variables resolving to declaration DIEs with matching signatures.
