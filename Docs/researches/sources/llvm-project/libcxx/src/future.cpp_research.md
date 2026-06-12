# Research: sources/llvm-project/libcxx/src/future.cpp

## Purpose
This file implements shared-state mechanics and error reporting for the `void` specialization of `std::future`, `std::promise`, and `std::shared_future`, plus the `future_category` error category.

## Important APIs and Data Structures
Key definitions include `__future_error_category`, `future_category()`, `future_error`, `__assoc_sub_state` readiness methods, `future<void>` constructor/destructor/get, `promise<void>` constructor/destructor/get_future/setters, and `shared_future<void>` destructor/assignment. The shared state uses a mutex, condition variable, state flags such as `__constructed`, `ready`, and `deferred`, an `exception_ptr`, and reference counting inherited from shared-count infrastructure.

## Control Flow
`future_category` returns a constinit static category object wrapped in a union to avoid destruction. `__future_error_category::message` maps `future_errc` values to human-readable diagnostics.

Shared-state setters lock the mutex, reject already satisfied states, set constructed/ready bits or exceptions, and notify waiters. Thread-exit setters register the state with thread-local data instead of notifying immediately. Waiting calls `__sub_wait`, which executes deferred work once or blocks on the condition variable until ready. `future<void>::get` consumes the state pointer, waits, and rethrows stored exceptions through `copy`. `promise<void>` destructor injects `broken_promise` if exceptions are enabled and the state still has an observing future.

## Dependencies
The file depends on `<future>` and `<string>`, and indirectly on libc++ mutex, condition variable, exception, error-code, and shared-count internals declared in headers.

## Integration Points
This implementation backs the public `<future>` API for `void` states. It integrates with `__thread_local_data()` for `set_value_at_thread_exit`, with `std::__throw_future_error`, with the shared reference-counting base, and with deferred async execution via virtual `__execute`.

## Risks
Correctness depends on precise locking and state flag transitions. Promise destruction must not report broken promises after a value or exception is set, but must do so when a future still observes an unsatisfied state. Deferred execution unlocks before running work to avoid deadlocks. Reference counting and `future<void>::get` state consumption are ABI-sensitive and must avoid leaks or use-after-free.

## Test and Build Signals
Tests should cover all `future_errc` messages, `future_category` identity, promise/future get behavior, double satisfaction errors, no-state errors, broken promise propagation, exception propagation, shared_future assignment reference counts, deferred execution, and thread-exit readiness. Build checks should include exception-enabled and exception-disabled configurations.
