# Research: sources/gcc/libitm/testsuite/libitm.c/simple-1.c

## Purpose
Provides a minimal regression test that sequential transactions leave runtime state consistent for later transactions.

## Important APIs/Data Structures
Uses one static counter `x`, helper `start`, and two `__transaction_atomic` increments.

## Control Flow
`main` runs the same transaction twice and asserts that the cumulative result is `2`.

## Dependencies
Depends only on compiler TM syntax and baseline libitm commit behavior.

## Integration Points
Acts as a general smoke test across begin, commit, and reset paths regardless of which backend is selected.

## Risks
Very shallow coverage; it detects gross state corruption but not concurrency, rollback, or mode-switch bugs.

## Test/Build Signals
Useful as a cheap sanity check that repeated transaction setup/teardown works.
