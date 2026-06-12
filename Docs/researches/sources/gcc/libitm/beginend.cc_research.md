# Research: sources/gcc/libitm/beginend.cc

## Purpose
Implements the core transaction lifecycle for libitm: thread registration, transaction begin, commit, abort, rollback, and thread-exit cleanup. This is the runtime control center where method selection, HTM fast paths, snapshot IDs, and per-thread state transitions are coordinated.

## Important APIs/Data Structures
Key APIs include `gtm_thread::begin_transaction`, `gtm_thread::trycommit`, `gtm_thread::rollback`, `_ITM_commitTransaction`, `_ITM_commitTransactionEH`, and `gtm_transaction_cp::commit`. Important shared state includes `gtm_thread::serial_lock`, `list_of_threads`, `number_of_threads`, `global_tid`, TLS state via `gtm_thr()`/`set_gtm_thr`, and the thread-exit key created with `pthread_key_create`.

## Control Flow
Construction of `gtm_thread` registers the thread globally and configures thread-exit cleanup. `begin_transaction` validates properties, optionally attempts an HTM fast path, allocates or reuses thread state, chooses a dispatch path, assigns transaction IDs in blocks, and prepares nesting/checkpoint state; later `trycommit` either elides work for special modes or commits snapshot, undo-log, user actions, and allocations, while rollback unwinds logs, dispatch state, and nested checkpoints after abort paths.

## Dependencies
Includes `libitm_i.h` and `pthread.h`, and depends heavily on the target-specific `gtm_jmpbuf`, TLS support, and optional HTM helpers supplied by `config/*/target.h` and `config/*/sjlj.S`. It also integrates with allocation logging from `alloc.cc`, dispatch logic, exception setup, and the read/write lock implementation selected for the target.

## Integration Points
Assembly entry stubs such as `_ITM_beginTransaction` in `config/*/sjlj.S` call into `GTM_begin_transaction`, which lands in this file’s logic. Commit and abort entry points used by instrumented code terminate here, and transaction method objects exposed through `abi_disp()` are driven from this control loop.

## Risks
This file concentrates concurrency, TLS, nesting, and HTM interactions, so small ordering mistakes can cause hangs, privatization-safety regressions, or invisible state corruption. The mixed support for optional fast paths and target-specific TLS also means configuration mismatches can surface here as runtime-only failures.

## Test/Build Signals
Strong signals are nested transaction, abort, exception, thread-exit, and HTM fallback tests across multiple architectures. Build failures often indicate missing target hooks or TLS definitions; runtime regressions typically show up as stuck commits, repeated aborts, or leaked per-thread state.
