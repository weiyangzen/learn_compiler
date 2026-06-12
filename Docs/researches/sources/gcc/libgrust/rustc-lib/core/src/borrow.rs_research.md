# Research: sources/gcc/libgrust/rustc-lib/core/src/borrow.rs

## Purpose
This module defines the `Borrow` and `BorrowMut` traits, which let types expose borrowed views of an underlying representation while promising compatibility with traits like `Eq`, `Ord`, and `Hash` when generic code depends on it.

## Important APIs/Data Structures
- `Borrow<Borrowed>` provides `borrow(&self) -> &Borrowed`.
- `BorrowMut<Borrowed>` extends `Borrow` with `borrow_mut(&mut self) -> &mut Borrowed`.
- Blanket impls exist for `T`, `&T`, and `&mut T`, so ordinary references automatically participate.

## Control Flow
- There is almost no runtime control flow; the module is mostly trait definitions plus identity-style implementations.
- The important logic is semantic rather than executable: generic code assumes borrowed and owned forms behave identically for equality, ordering, and hashing.

## Dependencies
- The file is nearly self-contained. Its main “dependencies” are conceptual ties to `Eq`, `Ord`, `Hash`, and `AsRef`, discussed heavily in the docs.

## Integration Points
- Collection APIs like `HashMap::get` rely on `Borrow` to accept lookup keys in a cheaper borrowed form while preserving hashing/equality semantics.
- Other core types, including arrays in `array/mod.rs`, implement these traits to expose slice views.
- `BorrowMut` is the mutable analog for code that needs write access through an abstract representation.

## Risks
- The major risk is semantic misuse: a type can expose `&Q` but still be invalid as `Borrow<Q>` if its `Hash`/`Eq`/`Ord` behavior differs from `Q`.
- The module docs explicitly use a case-insensitive string wrapper as the counterexample; using `Borrow` where only `AsRef` is sound will break generic collections.
- Because the traits are so lightweight, incorrect implementations compile easily and fail only indirectly in downstream algorithms.

## Test/Build Signals
- Both traits and the blanket impls are long-stable.
- The strongest validation signal is documentation: the file contains extensive explanatory examples showing the intended collection semantics and the failure mode when those semantics are violated.
