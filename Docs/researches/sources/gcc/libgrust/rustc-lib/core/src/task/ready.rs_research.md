# Research: sources/gcc/libgrust/rustc-lib/core/src/task/ready.rs

## Purpose
This file defines the unstable `ready!` macro, a small but important ergonomic helper for polling code that extracts a ready value or returns `Poll::Pending` early.

## Important APIs/Data Structures
- `pub macro ready($e:expr)` is the only API.
- It pattern-matches on `$crate::task::Poll::{Ready, Pending}` and returns the inner value for `Ready`.

## Control Flow
- The macro expands to a `match` over the input expression.
- `Poll::Ready(t)` yields `t`.
- `Poll::Pending` performs an early `return Poll::Pending;`, effectively baking short-circuiting into the caller’s control flow.
- Because this is macro expansion rather than a function, the `return` targets the caller’s surrounding function body.

## Dependencies
- Depends on the public `Poll` type via `$crate::task::Poll`.
- Uses `#[rustc_macro_transparency = "semitransparent"]` to control hygiene/expansion behavior within the compiler.

## Integration Points
- Re-exported through [task/mod.rs](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/src/task/mod.rs) as `core::task::ready`.
- Intended for manual implementations of `Future::poll` and similar poll-based combinators.
- Pairs naturally with `Poll` and `Context`, but does not itself interact with wake registration.

## Risks
- The macro assumes the surrounding function returns `Poll<_>`; using it in the wrong context causes confusing compile errors.
- Because it returns early on `Pending`, misuse can skip necessary cleanup or side effects if the caller does not structure code carefully.
- It remains unstable (`ready_macro`), so downstream stable code cannot rely on it without feature gates.

## Test/Build Signals
- The file includes detailed expansion examples that serve as executable doctest guidance for intended behavior.
- Its tiny surface means build failures are usually caused by macro hygiene or `Poll` path issues rather than complex logic errors.
