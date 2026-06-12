# Research: sources/gcc/libitm/testsuite/libitm.c/cancel.c

## Purpose
Validates nested cancellation semantics, especially `[[outer]]` cancellation and post-abort query state.

## Important APIs/Data Structures
Uses nested `__transaction_atomic` blocks, `__transaction_cancel`, `__transaction_cancel [[outer]]`, helper `cancel1`, and `_ITM_inTransaction`.

## Control Flow
Three scenarios run: inner cancel only, explicit outer cancel from nested code, and outer cancel followed by a helper call marked `transaction_may_cancel_outer`. After each case it checks that outer state reverted correctly and `_ITM_inTransaction()` reports `outsideTransaction`.

## Dependencies
Depends on libitm cancellation handling, nesting checkpoints, and query helpers from `query.cc`.

## Integration Points
Exercises rollback propagation through `gtm_thread`, nested transaction state, and serial fallback behavior when cancellation escapes outward.

## Risks
Focuses on state restoration, not on side structures like user actions or allocations during outer cancellation.

## Test/Build Signals
Strong direct signal for nested cancel correctness and transaction-state visibility after abort.
