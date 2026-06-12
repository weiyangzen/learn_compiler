# Research: sources/llvm-project/bolt/test/runtime/X86/jt-symbol-disambiguation.s

## Purpose
This X86-64 runtime regression test covers the case from LLVM issue 55004 where a symbol marking the end of a data table is colocated with the start of a jump table. It ensures BOLT moving the jump table does not also move the unrelated end-of-table symbol.

## Important APIs/data structures
The assembly exports `foo` and `_start`. `foo` contains `.JT1`, a PC-relative jump table with four `.long` entries. `_start` uses `.start_of_table` and `.end_of_table` labels as iterator bounds over three `.quad` values.

## Control flow
`foo` masks its input, computes a jump target from `.JT1`, and returns one of four values. `_start` calls `foo`, then loops from `.start_of_table` to `.end_of_table`, loading each element before exiting successfully.

## Dependencies
The lit pipeline uses `llvm-mc`, `llvm-strip`, `%clang`, libc, `llvm-bolt`, and Linux non-PIE linking with relocations.

## Integration points
The test integrates with BOLT jump-table relocation and symbol disambiguation logic under `--reorder-blocks=reverse -jump-tables=move`.

## Risks
If BOLT conflates colocated labels, `.end_of_table` may be rewritten as if it were `.JT1`, causing `_start` to iterate past the data table or terminate early. The fixture relies on stripped local symbols to mimic real binaries.

## Test/build signals
The optimized binary must run with sample arguments and exit normally. The absence of output is part of the success condition.
