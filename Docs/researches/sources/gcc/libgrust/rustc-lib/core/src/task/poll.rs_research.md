# Research: sources/gcc/libgrust/rustc-lib/core/src/task/poll.rs

## Purpose
This file defines `core::task::Poll<T>`, the fundamental readiness enum used by the Rust async model to represent either an immediately available value or a deferred computation that has registered for wakeup.

## Important APIs/Data Structures
- `enum Poll<T> { Ready(T), Pending }` is the central data structure, with `#[lang = "Ready"]` and `#[lang = "Pending"]` hooks.
- Generic helpers on `Poll<T>`: `map`, `is_ready`, and `is_pending`.
- Specialized helpers on `Poll<Result<T, E>>`: `map_ok` and `map_err`.
- Unstable specialized helpers on `Poll<Option<Result<T, E>>>`: `map_ok` and `map_err`.
- `impl From<T> for Poll<T>` turns any `T` into `Poll::Ready(T)`.
- Two `Try` impls let `?`-style control flow work with `Poll<Result<...>>` and `Poll<Option<Result<...>>>`.

## Control Flow
- Core methods are direct enum matches: `map` transforms only `Ready`, while `Pending` propagates unchanged.
- The `Try` implementations encode async propagation semantics. `into_result` separates terminal errors from pending state, and `from_ok`/`from_error` rebuild nested `Poll` shapes after `?`.
- `is_pending` delegates to `is_ready`, so readiness checks share one source of truth.

## Dependencies
- Uses `crate::ops::Try` to integrate with the language-level `?` machinery.
- Uses `crate::result::Result` for specialized async error propagation forms.
- No wake-specific dependencies exist here; this file stays purely in the value/state layer.

## Integration Points
- Re-exported by [task/mod.rs](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/src/task/mod.rs), making it the standard `core::task::Poll`.
- Consumed by `Future::poll`, stream-like polling APIs, and by the `ready!` macro in `task/ready.rs`.
- The `Try` impls are a language/runtime integration point because they shape how desugared `?` behaves in polling code.

## Risks
- The contract around `Pending` is semantic rather than enforced: callers returning `Pending` must arrange wakeups elsewhere, and misuse causes stalled tasks.
- Nested specializations (`Poll<Result<...>>`, `Poll<Option<Result<...>>>`) are easy to misunderstand; incorrect assumptions about which layer `map_ok` touches can introduce logic bugs.
- Because `Poll` is lang-item-adjacent and async-critical, even minor behavioral drift would have ecosystem-wide effects.

## Test/Build Signals
- The file derives broad comparison/debug traits, making behavior straightforward to exercise in unit and doctest coverage.
- Inline docs and examples on `From<T>` give direct build/test signals for expected stable behavior.
- Stability is mostly established since 1.36.0, while `poll_map`-related Option/Result helpers remain unstable and should be treated as feature-gated.
