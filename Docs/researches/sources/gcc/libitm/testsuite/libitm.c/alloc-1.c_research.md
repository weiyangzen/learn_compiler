# Research: sources/gcc/libitm/testsuite/libitm.c/alloc-1.c

## Purpose
Tests that a transaction-canceled allocation is rolled back cleanly.

## Important APIs/Data Structures
Uses `malloc`, `__transaction_atomic`, `__transaction_cancel`, and a `transaction_pure`/`noinline` helper `dont_optimize` to force the allocated pointer to be observed.

## Control Flow
`main` starts a transaction, allocates 23 bytes, touches the allocation through `dont_optimize`, then cancels the transaction. Successful completion means the runtime cleaned up without leaking visible state or crashing.

## Dependencies
Depends on compiler TM syntax support and libitm's allocation rollback machinery.

## Integration Points
Exercises the internal allocation log and outer-abort path described in `libitm_i.h` and EH/allocation support.

## Risks
The test is narrow: it confirms a basic cancel path, not repeated allocation churn or nested allocation rollback.

## Test/Build Signals
This file is itself a direct testsuite signal for transactional allocation undo behavior.
