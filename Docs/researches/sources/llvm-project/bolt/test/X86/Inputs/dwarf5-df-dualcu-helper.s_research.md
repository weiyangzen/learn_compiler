# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-dualcu-helper.s

## Purpose
This helper fixture is one half of a dual-compile-unit DWARF v5 test. It models `helper(int, int)` plus globals `z` and `d`, allowing BOLT to rewrite and correlate split-DWARF debug information across multiple linked translation units.

## Important APIs/Data Structures
The exported function is `_Z6helperii`; globals `z` and `d` are BSS objects. Debug data includes a skeleton unit, DWO compile unit, address table, string-offset tables, line table, and GNU pubnames marker. The DWO DIEs describe variables `z` and `d`, function `helper`, formal parameters `z_` and `d_`, and the `int` type.

## Control Flow
`_Z6helperii` saves arguments on the stack, adds `z_` into global `z`, adds `d_` into global `d`, multiplies the updated globals, and returns the product. Source line records map each update and the return expression to `helper.cpp`.

## Dependencies
The fixture depends on x86-64 ELF symbols, DWARF v5 split-DWARF sections, C++ function mangling, and address-table entries for code and global data. It has no external function calls.

## Integration Points
It pairs with `dwarf5-df-dualcu-main.s`, whose `main` calls `_Z6helperii`. Together they exercise BOLT behavior when two CUs have distinct address tables, globals, function DIEs, and line tables in one linked binary.

## Risks
The function and globals are referenced from debug address tables and from the other object at link time. Renaming `_Z6helperii`, `z`, or `d` would break the cross-file scenario. DIE offsets and CU signatures are positional, so manual debug edits require careful synchronization.

## Test/Build Signals
The source comment records generation through `clang++ -g -gdwarf-5 -emit-llvm -S` followed by `llc -O0`. Build signals are successful assembly, exported `_Z6helperii`, `z`, and `d`, and BOLT output that preserves helper CU debug records when linked with the main fixture.
