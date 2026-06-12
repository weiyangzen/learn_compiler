# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/traits/collect.rs

## Purpose

This file defines the conversion and extension traits that let iterators become collections and vice versa. It is the foundation behind `collect()`, `for`-loop desugaring via `IntoIterator`, and collection growth through `Extend`.

## Important APIs/Data Structures

- `pub trait FromIterator<A>: Sized`
  - Required method: `fn from_iter<T: IntoIterator<Item = A>>(iter: T) -> Self`
  - Has a `rustc_on_unimplemented` diagnostic tailored to failed `collect` calls.
- `pub trait IntoIterator`
  - Associated types: `Item`, `IntoIter: Iterator<Item = Self::Item>`
  - Required method: `fn into_iter(self) -> Self::IntoIter`
  - Marked with `#[lang = "into_iter"]` and `#[rustc_diagnostic_item = "IntoIterator"]`
- Blanket impl: `impl<I: Iterator> IntoIterator for I`
- `pub trait Extend<A>`
  - Required method: `fn extend<T: IntoIterator<Item = A>>(&mut self, iter: T)`
  - Optional hooks: `extend_one`, `extend_reserve`
- Small concrete impl: `impl Extend<()> for ()`

## Control Flow

This file is mostly trait surface area rather than runtime logic. `IntoIterator` defines the entry path for any type used in `for` loops or iterator adapters expecting iterable input. The blanket impl makes every iterator trivially re-usable where an `IntoIterator` is expected.

`FromIterator` establishes the reverse flow: consume something iterable and construct a target collection or aggregate type. `Extend` covers in-place growth and provides the optimization hooks `extend_one` and `extend_reserve`, which higher-level iterator methods like `partition` and `unzip` can exploit.

The `Extend<()> for ()` impl is a sink implementation: it consumes unit items and drops them, which makes iterator pipelines over `()` compile cleanly.

## Dependencies

- The `Iterator` trait from sibling iterator trait modules
- Compiler integration via lang items and diagnostic attributes

## Integration Points

- `Iterator::collect()` delegates directly to `FromIterator::from_iter`.
- Many adapters in `iter/traits/iterator.rs` accept `IntoIterator` rather than bare `Iterator`, notably `chain`, comparison methods, and collection utilities.
- `Extend` powers `partition`, `unzip`, and collection growth in user code.
- `for` loops in the language rely on `IntoIterator` lowering, so this file is part of Rust syntax integration, not just library ergonomics.

## Risks

- Incorrect `FromIterator` or `Extend` impls in downstream types can silently break collection semantics.
- `extend_reserve` defaults to a no-op, so performance-sensitive collections must override it explicitly to avoid repeated reallocations.
- The blanket `IntoIterator for I where I: Iterator` is convenient but means method resolution around `into_iter` is central to many user-facing diagnostics.

## Test/Build Signals

- Rich docs demonstrate direct trait use, implicit `collect`, and `for`-loop behavior, indicating strong doc-test coverage.
- Compiler-specific attributes (`lang`, `rustc_diagnostic_item`, `rustc_on_unimplemented`) are build signals that this file is tightly coupled to language lowering and diagnostics.

