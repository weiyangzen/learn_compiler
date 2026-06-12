# Research: sources/gcc/libitm/testsuite/libitm.c/reentrant.c

## Purpose
Checks that transactions can be started from `transaction_pure` and `transaction_unsafe` code and that serial-lock reentrancy works.

## Important APIs/Data Structures
Uses `pure`, `unsafe`, nested `__transaction_atomic`/`__transaction_relaxed`, `_ITM_inTransaction`, pthreads, and shared counter `x`.

## Control Flow
The test executes pure and unsafe call chains in the main thread and in a fresh thread. It verifies that `pure` still runs inside a transaction, `unsafe` sees irrevocable mode, nested transactions succeed, and the serial lock is not left stuck across thread boundaries.

## Dependencies
Depends on serial/irrevocable dispatch behavior, transaction-state queries, and pthread support.

## Integration Points
Exercises `method-serial.cc`, retry fallback into irrevocable execution, and serial-lock/TLS lifecycle behavior.

## Risks
Focuses on a narrow reentrancy pattern; it does not cover contention-heavy reentrant cases.

## Test/Build Signals
Direct signal for reentrant TM entry and correct `inIrrevocableTransaction` reporting.
