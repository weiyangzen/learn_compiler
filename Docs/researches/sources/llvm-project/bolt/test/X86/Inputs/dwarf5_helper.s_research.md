# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5_helper.s

## Purpose
This file is the helper half of a DWARF v5 location-list test for BOLT. It models `foo.cpp` with a global `fooVar`, an inlinable-style helper `useFoo(int *)`, and `foo(int)` returning `argc + 4`. The key purpose is to exercise `.debug_loclists` and variable location expressions across optimized code.

## Important APIs/Data Structures
The executable symbols are `_Z6useFooPi`, `_Z3fooi`, and global object `fooVar`. `_Z6useFooPi` updates an integer through a pointer; `_Z3fooi` computes `argc + 4` directly. Debug data includes a `.debug_loclists` contribution with one offset entry, `DW_LLE_offset_pair` records, `DW_OP_reg5`, `DW_OP_breg5`, `DW_OP_constu`, `DW_OP_and`, and `DW_OP_stack_value` expressions. The compile unit includes `DW_TAG_variable`, `DW_TAG_subprogram`, `DW_TAG_formal_parameter`, abstract/inlined relationships, and `DW_AT_loclists_base`.

## Control Flow
`useFoo` performs an in-place add and returns. `foo` computes the same result with `leal 4(%rdi), %eax` and returns, reflecting optimized/inlined behavior. The debug location flow tracks where `argc` and derived local `x` are available before and after the computation.

## Dependencies
The file depends on x86-64 ELF, DWARF v5 location-list encoding, Clang optimized debug output, and the external ability to link with a main file that may reference `fooVar` or `foo`. It has no runtime library calls.

## Integration Points
BOLT uses this input with `dwarf5_main.s` to validate multi-file location-list rewriting. The global `fooVar`, optimized parameter locations, and loclist base are integration points for tests that compare variable locations after code movement.

## Risks
Location-list offsets are relative to `.Lloclists_table_base0` and address ranges are relative to function labels. Any instruction scheduling or label edit can invalidate the encoded range pairs. The optimized source comments and `DEBUG_VALUE` comments help preserve intent but are not consumed as DWARF.

## Test/Build Signals
Expected object output includes `_Z6useFooPi`, `_Z3fooi`, `fooVar`, and `.debug_loclists` with one entry. `llvm-dwarfdump --debug-loclists --debug-info` should show valid locations for `foo` variables and no invalid loclist offset diagnostics after BOLT rewriting.
