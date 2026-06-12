# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-cu-function-gc-helper.s

## Purpose
This fixture represents a minimal split-DWARF helper translation unit containing `int helper() { return 1; }`. It exists for BOLT tests around compile-unit handling when functions are retained or removed by garbage collection and debug info must continue to describe the surviving code correctly.

## Important APIs/Data Structures
The only code symbol is `_Z6helperv`, a C++-mangled zero-argument `helper` function. The debug data has a `.debug_info` skeleton unit, `.debug_info.dwo` compile unit, `.debug_abbrev` and `.debug_abbrev.dwo`, `.debug_str_offsets` and `.debug_str_offsets.dwo`, `.debug_str` and `.debug_str.dwo`, `.debug_addr`, and `.debug_line`. The DIE structure contains a `DW_TAG_subprogram` for `helper` and a `DW_TAG_base_type` for `int`.

## Control Flow
`_Z6helperv` builds a simple frame, places `1` in `%eax`, tears down the frame, and returns. The line table maps the prologue, return statement, and epilogue to `helper.cpp`. The skeleton unit uses `DW_AT_low_pc` via an address index and `DW_AT_high_pc` as a size, while the DWO compile unit carries the semantic function DIE.

## Dependencies
The file depends only on the x86-64 assembler, DWARF v5 split-DWARF support, and C++ symbol mangling. There are no runtime library calls and no data dependencies outside the generated debug sections.

## Integration Points
It is intended to link beside the matching `dwarf5-df-cu-function-gc-main.s` fixture. BOLT tests can use the pair to observe how distinct split-DWARF compile units are kept, rewritten, or dropped when one unit's function is unused or garbage-collected.

## Risks
The test value comes from the precise separation between the skeleton unit and `.dwo` unit; accidental conversion to non-split debug info would change the scenario. The CU signature, DWO name, address table base, and DIE offsets are all positional and can be invalidated by uncoordinated edits.

## Test/Build Signals
The original source comment is a tiny `helper.cpp` and the emitted strings identify clang 17.0.0. Assembly success, a valid `_Z6helperv` symbol, and readable DWARF v5 skeleton/DWO units are the primary build signals. In a full BOLT test, expected signals are correct CU accounting and no dangling references after function garbage collection.
