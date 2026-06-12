# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/function.rs

## Purpose
This file defines the closure/function-call trait hierarchy: `Fn`, `FnMut`, and `FnOnce`. These lang-item traits are how Rust models callable values and how higher-order APIs express callability requirements.

## Important APIs/data structures
- `trait Fn<Args>: FnMut<Args>` with `extern "rust-call" fn call(&self, args: Args)`.
- `trait FnMut<Args>: FnOnce<Args>` with `extern "rust-call" fn call_mut(&mut self, args: Args)`.
- `trait FnOnce<Args>` with associated type `Output` and `extern "rust-call" fn call_once(self, args: Args)`.
- `mod impls` providing blanket impls for `&F` and `&mut F` wrappers around callable types.
- Attributes:
  - `#[rustc_paren_sugar]` enables `Fn(A) -> B` syntax.
  - `#[fundamental]` and `#[must_use]` shape trait semantics and diagnostics.
  - `#[rustc_on_unimplemented]` customizes common closure-related compiler errors.

## Control flow
- The trait hierarchy encodes increasing ownership requirements: `Fn` is immutable, `FnMut` mutable, `FnOnce` by-value.
- The wrapper impls in `mod impls` simply delegate call operations through dereferencing:
  - `&F` implements all three traits if `F: Fn`
  - `&mut F` implements `FnMut` and `FnOnce` if `F: FnMut`
- Runtime behavior of actual closures is compiler-generated; this file mainly specifies the callable ABI and trait relationships.

## Dependencies
- Compiler lang items `fn`, `fn_mut`, `fn_once`, and `fn_once_output`.
- Special `extern "rust-call"` ABI support.
- Trait system features for higher-ranked closure bounds and reference blanket impls.

## Integration points
- Re-exported by `ops/mod.rs`, used by iterators, combinators, async helpers, and nearly every higher-order standard-library API.
- Closure lowering in the compiler targets these traits directly.
- Diagnostics here materially affect user-facing errors when passing non-callable values or mismatched closure kinds.

## Risks
- This is a compiler-critical contract; changes to signatures, ABI, or supertrait relationships would break closure lowering and generic APIs.
- The reference blanket impls are subtle but necessary for ergonomics; mistakes here would surface as widespread trait-resolution regressions.
- `Fn`/`FnMut`/`FnOnce` distinctions are ownership-sensitive, so incorrect assumptions in downstream generic code can cause surprising move or mutability errors.

## Test/build signals
- The file embeds extensive docs covering closure categories and generic function bounds.
- There are no local unit tests, but these traits are exercised by essentially all Rust code using closures or function pointers.
- Stable lang-item and diagnostic attributes indicate a mature, heavily relied-on interface.
