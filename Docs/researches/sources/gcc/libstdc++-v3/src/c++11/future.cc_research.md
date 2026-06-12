# Research: sources/gcc/libstdc++-v3/src/c++11/future.cc

## Purpose
This file provides runtime support for `<future>`, especially the `future` error category and a small amount of shared-state readiness logic used when threads are available.

## Important APIs/Data Structures
It defines the internal `future_error_category`, the `future_category()` accessor, `__throw_future_error`, `future_error::~future_error`, and `future_error::what()`. Under `_GLIBCXX_HAS_GTHREADS` it also defines `__future_base::_Result_base`, and `_State_baseV2::_Make_ready::_S_run` / `_M_set`.

## Control Flow
The category’s `message(int)` converts `future_errc` values into fixed strings through a switch. For readiness signaling, `_Make_ready::_M_set` registers itself via `__at_thread_exit`, and `_S_run` later promotes the weak state pointer and stores `_Status::__ready` with release ordering before notifying waiters.

## Dependencies
The file includes `<future>` and `<bits/functexcept.h>`, and uses an internal constant-initialization wrapper for the singleton error category. The thread-exit path depends on `__at_thread_exit` declared as an extern from `condition_variable.cc`.

## Integration Points
This unit feeds all `future_error` exceptions and the standard `future_category()`. Its `_Make_ready` logic integrates with promise/future shared states and thread-exit notification semantics.

## Risks
The status store in `_S_run` is synchronization-sensitive; weakening ordering would risk observers missing readiness. The category singleton also relies on constant initialization to avoid static-init order problems.

## Test/Build Signals
Validation should include `future_errc` message mapping and promise/future readiness behavior when results become ready at thread exit. Thread support changes the available code paths substantially.
