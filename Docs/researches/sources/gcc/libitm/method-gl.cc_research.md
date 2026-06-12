# Research: sources/gcc/libitm/method-gl.cc

## Purpose
Implements the global-lock write-through TM backend, where one ownership record serializes updates and version-checks readers.

## Important APIs/Data Structures
Defines method group `gl_mg` with the global `orec`, lock-bit helpers, and version bounds. `gl_wt_dispatch` implements `pre_write`, `validate`, typed `load`/`store`, `memtransfer_static`, `memset_static`, `begin_or_restart`, `trycommit`, `rollback`, and `snapshot_most_recent`.

## Control Flow
Readers take a snapshot version, read data, then validate the single orec. Writers CAS the orec into a locked state, issue a release fence, undo-log prior bytes, write through, and finally release the orec with a bumped version at commit or rollback.

## Dependencies
Depends on `libitm_i.h`, `gtm_thread::shared_state`, the undo log, and dispatch macros from `dispatch.h`.

## Integration Points
Selected by `retry.cc` when `ITM_DEFAULT_METHOD=gl_wt`. Shares the same external `_ITM_*` ABI via the dispatch layer as other backends.

## Risks
Comments call out memory-order subtlety and privatization-safety coupling with `shared_state`. The single global orec limits scalability and requires careful deadlock avoidance with serial upgrades.

## Test/Build Signals
Indirectly covered by general transaction tests and by explicit method selection through environment-driven retry policy.
