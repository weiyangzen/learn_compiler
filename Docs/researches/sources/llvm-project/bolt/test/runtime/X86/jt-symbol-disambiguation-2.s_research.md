# Research: sources/llvm-project/bolt/test/runtime/X86/jt-symbol-disambiguation-2.s

## Purpose
This Linux X86-64 runtime test reproduces a BOLT jump-table symbol disambiguation case where an indexed data-object base address is expressed as `.object-8`, which lands inside a preceding jump table. It verifies that moving jump tables does not corrupt the adjacent data-table reference.

## Important APIs/data structures
The file is hand-written assembly with two executable symbols, `foo` and `_start`, a `.rodata` jump table `.JT1`, a data object `.object`, and a diagnostic string. `foo` dispatches through 32-bit PC-relative jump-table entries, while `_start` validates `.object` contents by summing three quadwords through an offset base pointer.

## Control flow
`_start` passes argc to `foo`, then iterates from index one through three using `%rsi = .object - 8`; the expected sum is `1368`. On success it calls `exit(0)`, and on mismatch it prints the runtime assertion message before `exit(1)`.

## Dependencies
The lit commands depend on `llvm-mc`, `llvm-strip`, `%clang`, libc, `llvm-bolt`, and Linux non-PIE linking with `-nostartfiles -nostdlib -lc`.

## Integration points
The test targets BOLT relocation handling, jump-table movement via `-jump-tables=move`, and block reordering via `--reorder-blocks=reverse`.

## Risks
The interesting risk is false symbol association: BOLT could treat the computed `.object-8` reference as a jump-table entry and move or rewrite it incorrectly. The test is sensitive to symbol stripping and relocation preservation.

## Test/build signals
Successful execution of `%t.exe.bolt 1 2 3` is the primary signal; failure prints the assertion string. The BOLT invocation uses `--relocs=1 --lite=0`.
