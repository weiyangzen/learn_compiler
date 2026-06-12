# Research: sources/gcc/libitm/testsuite/libitm.c/notx.c

## Purpose
Verifies that libitm query helpers behave correctly in a thread that has never executed a transaction.

## Important APIs/Data Structures
Uses pthreads, `_ITM_inTransaction`, `_ITM_getTransactionId`, and `_ITM_noTransactionId`.

## Control Flow
Two fresh threads independently call the query helpers. One must see `outsideTransaction`; the other must see `_ITM_noTransactionId`.

## Dependencies
Depends on TLS initialization behavior and query implementations in `query.cc`.

## Integration Points
Validates that merely linking libitm does not require pre-created transaction state in every thread.

## Risks
Coverage is intentionally narrow: it tests lazy initialization and benign no-transaction behavior, not any active transactional path.

## Test/Build Signals
Direct signal for query behavior before first transaction use and for pthread/TLS interaction.
