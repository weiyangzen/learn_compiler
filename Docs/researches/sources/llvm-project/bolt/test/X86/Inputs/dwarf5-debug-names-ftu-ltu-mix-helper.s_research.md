# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-names-ftu-ltu-mix-helper.s

## Purpose
This file is a DWARF v5 `.debug_names` fixture with both a compile unit and a local type unit. It defines `struct AMono { int x; };` and global variable `globalMono`, testing BOLT handling of name indexes that reference type-unit DIEs.

## Important APIs/data structures
The data symbol is `globalMono`. The debug data has a type unit in a COMDAT `.debug_info` contribution with signature `6412503741467814911`, a compile unit that declares `globalMono`, a declaration-only structure DIE referencing the type signature, `.debug_addr`, `.debug_str_offsets`, and `.debug_names`. The name index has one CU, one local TU, three buckets, and entries for `int`, `AMono`, and `globalMono`.

## Control flow
There is no executable function control flow. The object emits a BSS variable and debug index metadata.

## Dependencies
The fixture depends on DWARF v5 type units, `DW_FORM_ref_sig8`, `.debug_names` version 5 layout, and LLVM's `LLVM0700` augmentation format. It is intended to be linked with similar local/foreign type-unit fixtures.

## Integration points
BOLT must preserve or rewrite `.debug_names` unit lists and entry offsets while understanding that some indexed names point into a local type unit, not only the compile unit. This is important for mixed FTU/LTU debug-name tests.

## Risks
Changing the type signature, type-unit ordering, or `.debug_names` abbreviation table can invalidate the index. A BOLT path that assumes only compile-unit entries may drop `AMono` or misinterpret `DW_IDX_type_unit`.

## Test/build signals
Expected signals are successful assembly, `globalMono` as a global BSS object, and post-BOLT debug-name dumps retaining entries for `int`, `AMono`, and `globalMono` with valid CU/TU references.
