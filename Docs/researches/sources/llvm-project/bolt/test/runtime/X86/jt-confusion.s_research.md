# Research: sources/llvm-project/bolt/test/runtime/X86/jt-confusion.s

## Purpose
This test checks that BOLT jump-table detection distinguishes switch jump-table entries from ordinary function-pointer arrays.

## Important APIs and Data Structures
Important symbols are `foo`, `_start`, `check_fptr`, switch table `.L4`, and function-pointer array `funcs`. `funcs` stores addresses of `foo` and `_start` and must not be claimed as jump-table entries.

## Control Flow
The rewritten program calls `check_fptr` to assert that passed function pointers match `funcs`, then calls `foo(1)` through a switch and exits. BOLT runs with relocations enabled and the output is executed.

## Dependencies
It depends on x86_64 assembly, libc `exit`, BOLT jump-table analysis, relocation mode, and Linux execution.

## Integration Points
It integrates BOLT's data classification with correctness of function-pointer data after rewriting.

## Risks
If BOLT confuses `funcs` with switch table data, it may rewrite or claim entries incorrectly, causing `check_fptr` to fault.

## Test/Build Signals
Signals are successful BOLT rewrite and successful execution of `%t.exe.bolt`.
