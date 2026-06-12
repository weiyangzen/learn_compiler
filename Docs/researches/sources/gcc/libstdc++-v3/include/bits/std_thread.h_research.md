# Research: sources/gcc/libstdc++-v3/include/bits/std_thread.h

## Purpose

This header declares the core `std::thread` API and the minimal inline support around thread identity, startup wrapping, hashing, and `this_thread` helpers. It is the front-facing declaration layer for `<thread>`, with most platform-specific startup and join/detach implementations provided out of line when real thread support exists.

## Important APIs/data structures

- `class thread` with `join`, `detach`, `joinable`, `get_id`, `native_handle`, `swap`, and `hardware_concurrency`.
- Nested `class thread::id`, which wraps the backend `native_handle_type` and supports equality, ordering hooks, stream insertion friendship, and hashing.
- `_State` is the abstract base for the heap-allocated callable state run by a new thread.
- `_State_impl<_Callable>` stores a concrete wrapper and runs it through `_M_run()`.
- `_Invoker<_Tuple>` and alias `_Call_wrapper` decay and store the callable plus bound arguments, then execute them using `std::__invoke` over tuple elements.
- `this_thread::get_id()` and `this_thread::yield()` provide current-thread helpers.
- Optional ABI-compatibility structures under `_GLIBCXX_THREAD_ABI_COMPAT` maintain an older shared-pointer-based state path.

## Control flow

The templated `thread` constructor is the key inline path:

1. It rejects self-construction from another `thread` via `__not_same`.
2. It statically checks that the decayed callable and arguments are invocable after conversion to rvalues.
3. It packages the callable and arguments into `_Call_wrapper`, which stores a decayed tuple.
4. It allocates `_State_impl<_Wrapper>` and hands ownership to `_M_start_thread`.

The wrapper’s execution path is `_State_impl::_M_run() -> _Callable::operator()() -> _Invoker::_M_invoke(...) -> std::__invoke(...)`.

Lifetime management is strict: destroying or move-assigning over a joinable `thread` calls `std::__terminate()`. In non-threaded builds (`!_GLIBCXX_HAS_GTHREADS`), `join()` and `detach()` are inline stubs that throw `std::__throw_system_error(EINVAL)`, while `hardware_concurrency()` reports `0`.

## Dependencies

- `bits/c++config.h` for configuration macros.
- `<iosfwd>` and `bits/functional_hash.h` for `thread::id` streaming/hash integration.
- `<tuple>`, `bits/invoke.h`, `bits/refwrap.h`, and `bits/unique_ptr.h` for callable packaging.
- `bits/gthr.h` when thread support is enabled, or `bits/functexcept.h` and `<errno.h>` for stub behavior otherwise.

## Integration points

- This file is included by `<thread>` and interacts with out-of-line thread runtime pieces via `_M_start_thread`, `_State`, and `native_handle_type`.
- `thread::id` plugs into generic library facilities through `std::hash`, comparisons, and I/O formatting hooks.
- `this_thread` utilities integrate with the backend thread library through `__gthread_self()` and optional `__gthread_yield()`.
- The static helper `_M_thread_deps_never_run()` intentionally pulls in strong references to `pthread_create` and `pthread_join` during static linking.

## Risks

- Joinability rules are unforgiving; any regression in move or destruction behavior can turn into process termination.
- Thread support and non-thread-support builds have different control paths, so headers can appear correct in one configuration and fail in the other.
- Callable packaging depends on decay semantics and tuple invocation order; subtle changes there can alter how references or move-only argument patterns behave.
- ABI-compatibility branches add maintenance burden because both the modern `_State_ptr` path and the older shared-state path must stay coherent.

## Test/build signals

- Compile-time signal: requires C++11 or later and a consistent `_GLIBCXX_HAS_GTHREADS` configuration.
- Behavioral signal: tests should cover creation, move semantics, `joinable()`, destructor termination rules, `this_thread::get_id`, hashing/comparison of `thread::id`, and failure behavior in no-thread builds.
- Link/build signal: static-linking scenarios are significant because of the deliberate dependency-pinning helper for pthread symbols.
