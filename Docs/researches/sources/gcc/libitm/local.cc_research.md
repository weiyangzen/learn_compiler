# Research: sources/gcc/libitm/local.cc

## Purpose
Implements local undo-log rollback for memory writes and exports `_ITM_L*` logging entrypoints.

## Important APIs/Data Structures
Core logic is `gtm_undolog::rollback`, which replays logged bytes from the `vector<gtm_word>` undo buffer. Exports `GTM_LB`, `_ITM_LB`, and typed wrappers `_ITM_LU1` through `_ITM_LCE`.

## Control Flow
Rollback walks the undo log backward, reconstructs `(ptr,len,data)` tuples, skips writes overlapping libitm's own protected stack range, restores prior bytes with `__builtin_memcpy`, and truncates the log to a checkpoint size.

## Dependencies
Depends on `libitm_i.h`, `mask_stack_top`, `mask_stack_bottom`, and the per-thread undo log within `gtm_thread`.

## Integration Points
Used by serial and lock-based methods when they need rollback support. `stackundo.c` specifically targets the stack-overlap filtering behavior.

## Risks
The file documents a fragile stack-boundary hack caused by possible `memcpy` call frames. Any compiler/codegen change around inlining or stack layout could invalidate assumptions.

## Test/Build Signals
`stackundo.c` is the strongest direct signal. General correctness is also exercised by cancel/abort-oriented tests such as `alloc-1.c` and `cancel.c`.
