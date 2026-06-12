# Research: sources/gcc/libgrust/rustc-lib/core/src/bool.rs

## Purpose
This file adds convenience combinators directly onto the primitive `bool` type. It translates a boolean condition into optional values, either eagerly or lazily.

## Important APIs/Data Structures
- `bool::then_some<T>(self, t: T) -> Option<T>` eagerly wraps `t` in `Some` when the receiver is `true`.
- `bool::then<T, F: FnOnce() -> T>(self, f: F) -> Option<T>` lazily evaluates a closure only when the receiver is `true`.
- The implementation is attached through `#[lang = "bool"]`, making it part of the primitive bool definition.

## Control Flow
- Both methods are a single branch on `self`.
- `then_some` evaluates its argument before the call and simply selects `Some(t)` or `None`.
- `then` defers work until inside the `if self` branch, so the closure is not run for `false`.

## Dependencies
- There are no imported dependencies; the implementation only relies on `Option` and `FnOnce`, both already in the core prelude context for primitive impls.

## Integration Points
- These methods are ergonomic adapters for iterator pipelines, optional configuration, and guard-style APIs that already speak in `Option`.
- Because they live on `bool`, they complement rather than replace more general combinator traits.

## Risks
- `then_some` is eager, so expensive or side-effecting argument construction happens even when the result is `None`; callers needing laziness must use `then`.
- The file is tiny and feature-gated, so any semantic changes here would have immediate ecosystem surface impact despite limited implementation complexity.

## Test/Build Signals
- Both methods are still `#[unstable(feature = "bool_to_option", issue = "64260")]`.
- The embedded examples specifically distinguish eager `then_some` from lazy `then`, which is the primary semantic contract to verify.
