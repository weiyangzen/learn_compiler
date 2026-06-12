# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-debug-names-ftu-ltu-mix-main.s

## Purpose
This fixture models a split-DWARF C++ object with both a compile unit and a type unit, generated with `-fdebug-types-section`. It is intended for `.debug_names` tests covering mixed foreign/local type-unit references, especially for the `ASplit` type and `globalSplit` variable.

## Important APIs/Data Structures
The runtime symbols are `main` and global object `globalSplit`. Debug data includes an early `.debug_info.dwo` type unit for `ASplit`, a skeleton unit in `.debug_info`, a second `.debug_info.dwo` compile unit, `.debug_abbrev.dwo` entries for both `DW_TAG_type_unit` and `DW_TAG_compile_unit`, `.debug_line.dwo`, `.debug_addr`, and `.debug_names`. The type-unit signature is referenced by a declaration DIE using `DW_FORM_ref_sig8`.

## Control Flow
`main` is a linear function returning zero. The data section allocates `globalSplit` as four zeroed bytes. The debug flow is more important than the code flow: a DWO type unit defines `ASplit { int x; }`, then the compile unit declares `globalSplit`, references the type signature, and describes `main`.

## Dependencies
The fixture depends on DWARF v5 split-DWARF type units, signature references, string-offset tables, and `.debug_names` indexing. It also depends on x86-64 assembly and ELF symbol semantics for the `globalSplit` object.

## Integration Points
This input integrates with BOLT tests that verify `.debug_names` rebuilding or preservation when name indexes contain a mix of compile-unit and type-unit entries. The `ASplit`, `int`, `globalSplit`, and `main` names connect the name index to both code/data symbols and type DIEs.

## Risks
Type-unit signatures and DIE offsets are brittle: changing the type layout, string table, or unit order can break references from the compile unit to the type unit. `.debug_names` bucket counts, hashes, abbreviation codes, and entry offsets must remain synchronized with the DIE graph.

## Test/Build Signals
The leading command records `clang++ -g2 -gdwarf-5 -gpubnames -S -fdebug-types-section -gsplit-dwarf -fdebug-compilation-dir='.'`. Passing signals include successful assembly, a decodable DWO type unit plus compile unit, and `.debug_names` entries that resolve to the intended variable, subprogram, base type, and structure type after BOLT processing.
