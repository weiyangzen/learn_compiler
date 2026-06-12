# Research: sources/llvm-project/bolt/test/runtime/mark-funcs.c

## Purpose
This test verifies that BOLT's `--mark-funcs` trap-value emission does not break normal function execution.

## Important APIs/data structures
The program defines `dummy` and `main`. `dummy` prints `Dummy called`, and `main` checks its return value before printing `Main called`.

## Control flow
`main` calls `dummy`; if it returns nonzero, `main` returns one. Otherwise it prints the second line and returns zero.

## Dependencies
It depends on `%clangxx`, `llvm-bolt -lite=false --mark-funcs`, and `FileCheck`.

## Integration points
The test exercises BOLT function marking and trap-value emission while preserving callable code paths.

## Risks
Marking could accidentally alter function entry, prologue, or fall-through behavior. The test is narrow but catches obvious execution breakage.

## Test/build signals
Both original and bolted binaries must print `Dummy called` followed by `Main called`.
