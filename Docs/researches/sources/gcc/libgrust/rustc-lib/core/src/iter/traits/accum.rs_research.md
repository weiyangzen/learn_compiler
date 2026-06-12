# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/traits/accum.rs

## Purpose

This file defines the arithmetic accumulation traits behind `Iterator::sum()` and `Iterator::product()`. It supplies both the trait contracts and the standard-library implementations for primitive numbers, `Wrapping<T>`, `Result`, and `Option`.

## Important APIs/Data Structures

- `pub trait Sum<A = Self>: Sized`
  - Required method: `fn sum<I: Iterator<Item = A>>(iter: I) -> Self`
- `pub trait Product<A = Self>: Sized`
  - Required method: `fn product<I: Iterator<Item = A>>(iter: I) -> Self`
- Macro generators:
  - `integer_sum_product!` implements `Sum`/`Product` for integer primitives, references to them, and `Wrapping<T>`
  - `float_sum_product!` implements the same for `f32` and `f64`
- Container-aware impls:
  - `impl<T, U, E> Sum<Result<U, E>> for Result<T, E>`
  - `impl<T, U, E> Product<Result<U, E>> for Result<T, E>`
  - `impl<T, U> Sum<Option<U>> for Option<T>`
  - `impl<T, U> Product<Option<U>> for Option<T>`

## Control Flow

Primitive numeric impls use `iter.fold` with `Add::add` or `Mul::mul`, starting from the additive or multiplicative identity. The macros intentionally use trait methods rather than raw operators so debug overflow checks are preserved for integer types.

`Result` accumulation short-circuits through `iter::process_results(iter, |i| i.sum())` or `product()`, meaning iteration stops on the first `Err` and otherwise delegates the successful inner stream back through the same traits.

`Option` accumulation converts each `Option<U>` into `Result<U, ()>`, reuses the `Result` implementations, then drops the unit error with `.ok()`. That means `None` is also a short-circuiting failure signal.

## Dependencies

- `crate::iter`
- `crate::num::Wrapping`
- `crate::ops::{Add, Mul}`
- The generic iterator trait used in method signatures and folds

## Integration Points

- `iter/traits/iterator.rs` calls these traits from `Iterator::sum()` and `Iterator::product()`.
- `Result` and `Option` impls make collection-like short-circuit semantics consistent across iterator consumers.
- `Wrapping<T>` integration aligns arithmetic accumulation with explicit wrapping-number semantics used elsewhere in `core`.

## Risks

- Integer accumulation inherits overflow behavior from `Add::add`/`Mul::mul`; in debug builds that can panic.
- The semantics for `Option` and `Result` are intentionally early-exit, which may surprise callers expecting partial accumulation after an error.
- Custom downstream `Sum`/`Product` impls can alter what `Iterator::sum()` and `product()` mean for user-defined types, so trait coherence matters.

## Test/Build Signals

- The file contains doc examples for both normal arithmetic and short-circuiting `Result`/`Option` cases.
- Stability is fine-grained by feature introduction (`iter_arith_traits`, `iter_arith_traits_result`, `iter_arith_traits_option`, `wrapping_iter_arith`), signaling compatibility obligations per impl family.

