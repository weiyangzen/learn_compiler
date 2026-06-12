# Research: sources/llvm-project/bolt/test/runtime/X86/unclaimed-jt-entries.s

## Purpose
This test ensures BOLT accounts for unclaimed jump-table data relocations during indirect-branch post-processing and marks the function as non-simple when necessary.

## Important APIs/data structures
The assembly defines `func`, which dispatches through table `L4` using `jmp *L4-24(,%rdi,8)`. The `.rodata` table has eleven `.quad` entries, several pointing to the same case label.

## Control flow
Inputs corresponding to switch cases 3, 4, 6, 8, and 13 jump to labels returning values 1 through 5. An external C input file supplies program entry and argument handling.

## Dependencies
It depends on `llvm-mc`, `%clang`, `%S/Inputs/unclaimed-jt-entries.c`, `llvm-bolt`, and `FileCheck`.

## Integration points
The test integrates with BOLT jump-table analysis, data relocation claiming, and warning emission for unresolved relocations.

## Risks
Unclaimed entries can lead to overconfident CFG simplification or missing jump-table targets. The table base offset is unusual and intentionally leaves many entries pointing into one function.

## Test/build signals
BOLT must warn about `11 unclaimed data relocations`, and optimized runs for inputs 3, 4, 6, 8, and 13 must print the expected values.
