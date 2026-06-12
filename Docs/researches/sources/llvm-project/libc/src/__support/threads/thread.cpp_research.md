# Research: sources/llvm-project/libc/src/__support/threads/thread.cpp

## Purpose
Implements platform-independent thread-specific storage keys, per-thread values, and C++ thread-exit callback registration.

## Important APIs/Data Structures
`TSSKeyMgr` manages up to 1024 `TSSKeyUnit`s under a `Mutex`. `tss_values` is thread-local storage for `TSSValueUnit`s. `ThreadAtExitCallbackMgr` stores up to 1024 callbacks. Public functions include `new_tss_key`, `tss_key_delete`, `set_tss_value`, `get_tss_value`, and `__cxa_thread_atexit_impl`.

## Control Flow
Key creation scans for an inactive key. Per-thread values are assigned only for active keys and retain the key destructor. Thread finalization calls registered atexit callbacks in reverse order, then runs TSS destructors for non-null payloads.

## Dependencies
Depends on `thread.h`, `Mutex`, lock guards, arrays, optional, `FixedVector`, and libc thread-local storage macros.

## Integration Points
Linux thread exit calls `internal::call_atexit_callbacks`. C++ runtimes call `__cxa_thread_atexit_impl` for thread-local object destructors. Public pthread/C11 TSS APIs use the key/value functions.

## Risks
Fixed limits of 1024 keys and callbacks can be exhausted. `TSSKeyMgr::is_valid_key` indexes without a visible bounds check, so callers must pass valid-range keys. Destructor iteration is simple and may not implement repeated passes for destructors that repopulate TSS values.

## Test/Build Signals
Tests should cover key exhaustion, key deletion, invalid key access, per-thread isolation, destructor invocation order, C++ TLS destructor registration, and null destructor/value behavior.
