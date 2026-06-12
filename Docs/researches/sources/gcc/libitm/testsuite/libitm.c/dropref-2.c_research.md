# Research: sources/gcc/libitm/testsuite/libitm.c/dropref-2.c

## Purpose
Tests that `_ITM_dropReferences` forces part of a transaction's writes to become durable before a later cancel.

## Important APIs/Data Structures
Uses shared buffer `pp`, `_ITM_dropReferences(pp, 50)`, transactional writes, and `__transaction_cancel`.

## Control Flow
The transaction overwrites 100 bytes, drops references for the first half, then cancels. Afterward the test expects bytes `0..49` to retain the transactional value and `50..99` to revert.

## Dependencies
Depends on `_ITM_dropReferences` semantics and backend support for partial write-through/commit behavior.

## Integration Points
Targets the runtime's drop-reference handling, which interacts with write logging and commit/rollback boundaries.

## Risks
Marked `dg-xfail-run-if "unsupported"`, so the feature is known to be backend/platform-sensitive.

## Test/Build Signals
Direct signal for partial commit behavior; expected-failure annotation is itself a compatibility signal.
