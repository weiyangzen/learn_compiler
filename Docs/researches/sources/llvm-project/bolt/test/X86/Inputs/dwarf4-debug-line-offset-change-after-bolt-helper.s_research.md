# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-debug-line-offset-change-after-bolt-helper.s

## Purpose
This file is a helper object for a BOLT test covering DWARF v4 type units and debug-line offset rewriting. It defines a global `f2` of type `Foo` and emits both `.debug_types` and `.debug_info` records that refer to the same line table.

## Important APIs/data structures
The executable data symbol is `f2` in `.bss`. The debug structures are a `.debug_types` type unit with signature `7448148824980338162`, a `DW_TAG_structure_type` named `Foo`, a member `i`, and a compile unit containing a global variable DIE for `f2`. The CU references the type through a declaration DIE carrying `DW_AT_signature`, and both unit kinds use `.Lline_table_start0` as `DW_AT_stmt_list`.

## Control flow
There is no function control flow in this fixture; it is data and debug metadata only. The assembler emits the type unit first, then the object symbol, then the abbrev/debug-info sections and the line-table anchor.

## Dependencies
The file depends on `-fdebug-types-section` style DWARF v4 type-unit support and on consumers understanding `DW_FORM_ref_sig8`. It also depends on BOLT updating `DW_AT_stmt_list` offsets consistently when `.debug_line` content changes after rewriting.

## Integration points
This helper is linked with the main object in the debug-line offset change test. Its type unit and compile unit give BOLT multiple debug units that may need line-table offset updates, making it a regression fixture for offset accounting across `.debug_info` and `.debug_types`.

## Risks
The most fragile fields are the type signature, type DIE offset, and `DW_AT_stmt_list` references. If the type-unit body changes without updating the signature or type DIE offset, consumers can fail to resolve `Foo`. If BOLT updates only compile-unit line offsets and forgets type-unit offsets, this helper exposes the bug.

## Test/build signals
The expected build signal is clean `llvm-mc -dwarf-version=4` assembly. Useful post-build signals are `llvm-dwarfdump --debug-types --debug-info --debug-line` showing a resolvable `f2` variable, a valid `Foo` type signature reference, and valid line-table offsets before and after BOLT.
