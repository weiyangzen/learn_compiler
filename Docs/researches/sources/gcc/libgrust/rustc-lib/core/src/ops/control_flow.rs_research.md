# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/control_flow.rs

## Purpose
This file introduces `ControlFlow<B, C>`, a small enum used to model structured early-exit from traversal-style APIs such as `try_fold` and `try_for_each`. It bridges loop-like control decisions with the unstable `Try` trait.

## Important APIs/data structures
- `enum ControlFlow<B, C = ()>` with variants:
  - `Continue(C)`
  - `Break(B)`
- `impl Try for ControlFlow<B, C>` mapping `Continue` to success and `Break` to failure.
- Convenience methods:
  - `is_break`
  - `is_continue`
  - `break_value`
  - `from_try`
  - `into_try`
- Associated constants:
  - `ControlFlow::<B, ()>::CONTINUE`
  - `ControlFlow::<(), C>::BREAK`

## Control flow
- `Try::into_result` pattern-matches the enum and translates it to `Result<C, B>`.
- `from_error` and `from_ok` invert that mapping to preserve `?`-style behavior.
- `from_try` accepts any `R: Try`, converts it through `Try::into_result`, and stores successful values as `Continue` while wrapping failures back into `R` and then into `Break`.
- `into_try` reverses the process by either reconstructing `R` from `Ok` or returning the already-wrapped break value.

## Dependencies
- Depends directly on `crate::ops::Try`.
- Uses standard derives and `matches!` for convenience predicates.

## Integration points
- Intended for iterator and traversal APIs that want an early-exit signal without committing to `Result` or `Option`.
- Sits in `core::ops` beside `Try`, making it part of the experimental control-flow abstraction layer used by higher-level library code.

## Risks
- The API is explicitly unstable, so signatures and semantics may still move.
- `from_try` stores `Break(Try::from_error(v))` rather than the raw error type, which is subtle but important when composing nested `Try` carriers.
- Because it overloads the success/failure split for non-error control flow, misuse can obscure intent in generic code.

## Test/build signals
- The file has embedded examples for `BREAK` and `CONTINUE` constants but no dedicated test module.
- The strongest build signal is trait coherence with `Try`; if that contract changes, this file is directly affected.
- Unstable attributes indicate experimental status and lower compatibility guarantees than the stable `ops` traits.
