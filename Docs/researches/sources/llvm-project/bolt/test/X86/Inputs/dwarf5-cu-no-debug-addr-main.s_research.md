# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-cu-no-debug-addr-main.s

## Purpose
This companion file provides a normal DWARF v5 `main` compile unit for tests that also include a CU without usable debug address metadata. It represents a simple `int main() { return 0; }`.

## Important APIs/data structures
The exported API is `main`. Debug data contains a conventional compile unit with `DW_AT_low_pc`, `DW_AT_high_pc`, `DW_AT_addr_base`, a `DW_TAG_subprogram` for `main`, an `int` base type, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`. The address table contains `.Lfunc_begin0`.

## Control flow
The function creates a frame, stores an unused zero in the stack frame, returns zero in `%eax`, restores `%rbp`, and returns. There are no branches or calls.

## Dependencies
The file has no external runtime symbol dependencies. It depends on normal DWARF v5 address-table handling and x86-64 frame/unwind directives.

## Integration points
In a mixed-object BOLT test, this file supplies the healthy CU path. BOLT should rewrite or preserve this CU using its valid address base while separately tolerating the helper CU that lacks one.

## Risks
The fixture's value is partly in contrast with the malformed helper CU. If this main CU loses `DW_AT_addr_base` or gains unusual metadata, it stops being a clean control case. Recompilation may also change frame layout and line opcodes.

## Test/build signals
Expected signals include successful assembly, BOLT recognizing `main` as a valid function range, and post-BOLT debug info retaining a valid `DW_AT_addr_base` and line-table reference for `main.cpp`.
