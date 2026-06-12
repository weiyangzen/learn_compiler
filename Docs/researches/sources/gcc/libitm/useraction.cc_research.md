# Research: sources/gcc/libitm/useraction.cc

## Purpose
Implements registration and execution of user-supplied commit and undo callbacks.

## Important APIs/Data Structures
Uses `gtm_thread::user_action`, `rollback_user_actions`, `commit_user_actions`, `_ITM_addUserCommitAction`, and `_ITM_addUserUndoAction`. Each action stores a function pointer, argument, commit/undo flag, and resuming transaction ID field.

## Control Flow
Undo actions are run in reverse order during rollback by popping entries from the action vector. Commit actions are scanned in insertion order on commit. Registration appends a new `user_action` into the current thread's vector and validates that commit actions do not request resume IDs other than `_ITM_noTransactionId`.

## Dependencies
Depends on `libitm_i.h`, `gtm_thr()`, the vector container, and fatal-error reporting.

## Integration Points
Provides the implementation behind public ABI hooks declared in `libitm.h`. These callbacks participate in the outer transaction lifecycle.

## Risks
Callback execution ordering is policy-sensitive and external code can misbehave. Commit actions currently reject nontrivial resumption semantics outright.

## Test/Build Signals
No dedicated listed tests in this work item. Coverage is indirect through transaction rollback/commit infrastructure.
