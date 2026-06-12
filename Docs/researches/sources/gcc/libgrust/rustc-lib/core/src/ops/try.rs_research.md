# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/try.rs

## Purpose
This file defines the unstable `Try` trait, the abstraction behind the `?` operator. It generalizes early-return behavior beyond `Result` and `Option` by splitting a type into success and failure views plus reconstruction hooks.

## Important APIs/data structures
- `trait Try` with associated types:
  - `Ok`
  - `Error`
- Required methods:
  - `into_result(self) -> Result<Ok, Error>`
  - `from_error(Error) -> Self`
  - `from_ok(Ok) -> Self`
- Lang items:
  - `try`
  - `into_result`
  - `from_error`
  - `from_ok`
- `rustc_on_unimplemented` diagnostics customized for misuse of `?`.

## Control flow
- `?` desugaring conceptually calls `into_result`.
- If the result is `Ok`, evaluation continues with the unwrapped success value.
- If the result is `Err`, the error is converted with `From::from` as needed and rewrapped via `from_error` in the enclosing function’s return type.
- `from_ok` provides the symmetric reconstruction path for success values.

## Dependencies
- Compiler desugaring for the question-mark operator.
- Standard `Result` as the intermediate success/failure shape used by the trait contract.
- rustc diagnostic machinery for improved error messages.

## Integration points
- Used by `ControlFlow` in `ops/control_flow.rs`.
- Intended as the generic control-flow substrate for `Result`, `Option`, and other early-exit carriers.
- Re-exported from `ops/mod.rs` under an unstable feature gate.

## Risks
- This trait is unstable and deeply compiler-coupled; semantic changes affect `?` lowering and any experimental code built on `Try`.
- The success/error terminology can be misleading when the trait is used for non-error control flow, as with `ControlFlow`.
- Incorrect impls can make `?` branch in surprising ways or violate conversion expectations.

## Test/build signals
- The file has no unit tests and only short documentation, so its main validation comes from compiler tests exercising `?` desugaring.
- The custom on-unimplemented messages are an important maintenance signal because they shape common user diagnostics.
- Unstable feature gating reflects an evolving design rather than a frozen public contract.
