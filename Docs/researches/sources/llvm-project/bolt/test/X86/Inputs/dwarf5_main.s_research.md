# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5_main.s

## Purpose
This file is the main half of the DWARF v5 location-list fixture paired with `dwarf5_helper.s`. It models optimized `main.cpp` with `use(int *, int *)`, external `fooVar`, and `main(int, char **)`. It stresses BOLT handling of multiple `.debug_loclists` entries and computed variable locations after optimization.

## Important APIs/Data Structures
The file defines `_Z3usePiS_` and `main`; it references external `fooVar`. The debug data contains two loclist entries, a compile unit with `DW_AT_loclists_base`, subprogram DIEs for `use` and `main`, formal parameters, variables `x` and `y`, pointer types, and base types. Location expressions include register locations, base-register arithmetic, constants, bit operations, and stack-value expressions that represent optimized values rather than memory slots.

## Control Flow
`use` adds four to `*x`, subtracts two from `*y`, and returns. Optimized `main` loads `fooVar`, represents `y` as `fooVar + 3` and then `fooVar + 1`, represents `x` as `argc + 4`, computes `argc + fooVar + 5`, and returns it. The debug loclists describe the changing availability of `x` and `y` across this short optimized sequence.

## Dependencies
The source depends on x86-64 ELF, DWARF v5 location-list support, Clang optimized debug-info conventions, and an external definition of `fooVar` for linking. It is meant to be used with the helper fixture that defines `fooVar`.

## Integration Points
BOLT's DWARF rewriting must update address ranges in the loclists while preserving the value expressions. This file is a direct integration point for tests that inspect `DW_AT_location` on optimized local variables and formal parameters across linked translation units.

## Risks
Because values are optimized into expressions rather than stack slots, a naive rewrite could preserve ranges but corrupt semantics by mishandling expression bytes. Loclist offset-count tables and `.debug_addr` bases must remain synchronized. The external `fooVar` reference also means standalone linking requires the helper object or another definition.

## Test/Build Signals
A valid build has `_Z3usePiS_`, `main`, an undefined `fooVar` relocation, `.debug_loclists` with two entries, and a compile unit for `main.cpp`. `llvm-dwarfdump --debug-loclists` should show two coherent lists for `x` and `y` and no range errors after BOLT processing.
