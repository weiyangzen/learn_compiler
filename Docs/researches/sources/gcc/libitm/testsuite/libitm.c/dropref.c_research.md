# Research: sources/gcc/libitm/testsuite/libitm.c/dropref.c

## Purpose
Smoke-tests `_ITM_dropReferences` with a null/undefined pointer path to ensure the call can be issued inside a transaction.

## Important APIs/Data Structures
Uses global `char *pp` and `_ITM_dropReferences(pp, 555)` inside `__transaction_atomic`.

## Control Flow
`main` starts one transaction, calls `_ITM_dropReferences`, and exits. There are no data checks; survival is the assertion.

## Dependencies
Depends on compiler TM syntax and libitm's `dropReferences` entrypoint.

## Integration Points
Provides minimal coverage of the drop-reference ABI independent of detailed buffer-state validation.

## Risks
Because it lacks correctness assertions and is marked unsupported on some targets, it mainly guards against crashes or obvious rejection.

## Test/Build Signals
Expected-failure metadata indicates platform variance. The file is a low-cost ABI reachability test.
