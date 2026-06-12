# Research: sources/gcc/libitm/testsuite/libitm.c/stackundo.c

## Purpose
Exercises rollback when undo logging interacts with stack-resident data and nested call frames.

## Important APIs/Data Structures
Uses stack array `x[1000]`, noinline helpers `test1` and `test2`, and a transaction that cancels if `test1()` returns nonzero.

## Control Flow
`test1` fills a stack array with indices and returns `x[12]` through `test2`, which is nonzero, forcing `__transaction_cancel`. Success means rollback logic did not corrupt libitm's own stack frames.

## Dependencies
Depends on undo-log rollback in `local.cc`, especially the stack-range filtering logic.

## Integration Points
This is the practical regression test for the file-local comments in `gtm_undolog::rollback` about stack masking and `memcpy` frame assumptions.

## Risks
The test is tuned to one representative stack pattern; compiler optimization changes could alter the exact stress shape.

## Test/Build Signals
Direct signal for stack-overlap handling during rollback.
