# Research: sources/llvm-project/libcxx/include/__stop_token/stop_state.h

## Purpose
Implements the shared internal stop state used by `stop_source`, `stop_token`, and `stop_callback`.

## Important APIs/Data Structures
`__stop_callback_base` is an intrusive list node containing a callback trampoline, completion flag, and destroyed flag pointer. `__stop_state` stores a packed atomic `__state_` with stop-request bit, callback-list lock bit, and stop-source counter, plus an intrusive reference count, callback list, and requesting thread id.

## Control Flow
`__request_stop` atomically sets requested and locks the callback list, records the requesting thread, then pops callbacks one by one, unlocking while invoking and relocking afterward. `__add_callback` either invokes immediately if stop is already requested, declines if no source exists, or inserts into the callback list. `__remove_callback` removes a listed callback or waits/marks destruction if a request thread has already popped it for invocation.

## Dependencies
Uses `__atomic_unique_lock`, intrusive list nodes, thread id, atomics, assertions, and C++20 thread configuration.

## Integration Points
Referenced by intrusive shared pointer traits. Public stop-token classes delegate all stop-request, stop-possible, callback registration, and callback removal semantics to this state.

## Risks
This is the concurrency-critical header. Memory orders implement standard synchronization between callback registration, request_stop, and stop_requested. Self-destruction during callback invocation requires the `__destroyed_` local flag path. The packed state counter can overflow if too many sources are copied.

## Test/Build Signals
Available only in C++20 with threads enabled. Tests should include idempotent request, concurrent callback add/remove/request, callback self-destruction, waiting for callbacks on other threads, source-counter underflow/overflow assertions, and stop_possible after source destruction.
