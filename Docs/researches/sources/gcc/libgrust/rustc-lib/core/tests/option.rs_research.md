# Research: sources/gcc/libgrust/rustc-lib/core/tests/option.rs

## Purpose
Provides broad behavioral coverage for `core::option::Option`, including ownership transfer, combinators, iterators, deref adapters, `Try` integration, const methods, replacement semantics, ordering, and destructor behavior.

## Important APIs/data structures
- `Option<T>` and `NoneError`
- Combinators: `and`, `and_then`, `or`, `or_else`, `unwrap`, `unwrap_or`, `unwrap_or_else`, `replace`
- Iteration adapters: `iter`, `iter_mut`, `IntoIterator` for `&Option` and `&mut Option`
- Copy/clone adapters: `copied`, `cloned`
- Deref adapters: `as_deref`, `as_deref_mut`
- Const-friendly methods: `as_ref`, `is_some`, `is_none`
- Test-local helper types with `Drop` implementations to track resource movement

## Control flow
The file is organized as many focused unit tests. Early tests validate pointer/string/resource preservation through `unwrap` and `take`. Middle sections cover logical combinators and panic cases, then iterator semantics and ordering. Later sections check higher-level adapters (`copied`, `cloned`, `Try`, deref helpers, `replace`) and const-context usability. The final `test_unwrap_drop` manually pattern-matches `Option` to prove destructor execution remains correct when values are extracted.

## Dependencies
- Depends on `core::option::*`, `core::mem`, `core::cell::Cell`, and `core::ops::DerefMut`.
- Uses `Box`, `String`, `Vec`, `Rc`, and `RefCell` in the test runtime for ownership-sensitive cases.

## Integration points
- Serves as the behavior contract for the standard `Option` abstraction that pervades the rest of `core`.
- Explicitly ties `Option` to iterator traits, `Try` desugaring with `?`, and const-evaluable APIs.

## Risks
- Many tests encode exact semantics for ownership, iteration, and panic behavior, so internal implementation changes must preserve these user-visible contracts.
- `NoneError`-based `Try` coverage reflects a specific historical design; changes to `Try` plumbing would have broad consequences here.
- Resource and pointer-preservation tests assume no hidden moves or reallocations occur during `Option` extraction.

## Test/build signals
- Large direct unit coverage with both success and `#[should_panic]` paths.
- Const-context tests provide compile-time signals in addition to runtime assertions.
