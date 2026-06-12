# Research: sources/gcc/libgrust/rustc-lib/core/tests/mem.rs

## Purpose
This file covers a representative slice of `core::mem` behavior: size and alignment queries, value-level variants of those queries, swap/replace utilities, unsafe transmute operations, and the trait properties of enum discriminants.

## Important APIs and Data Structures
The tests use `size_of`, `size_of_val`, `align_of`, `align_of_val`, `swap`, `replace`, `transmute_copy`, `transmute`, and `Discriminant<T>`. The most unusual structure is `::core::raw::TraitObject`, used to inspect a boxed trait object's data pointer after transmutation.

## Control Flow
The file starts with simple layout assertions for fixed-width integers, then uses `#[cfg(target_pointer_width = "...")]` branches to check platform-specific `usize` and pointer layouts. Later tests verify that `swap` and `replace` move values as expected, that `transmute_copy` copies bytes correctly, and that unsafe transmutation can round-trip a boxed trait object and convert a `String` into its underlying `Vec<u8>`. The final test is purely trait-bound oriented, asserting that `Discriminant<T>` remains `Send + Sync` even when the enum payload is not.

## Dependencies
It imports `core::mem::*` and relies on crate-level feature gates such as `raw` and `unsafe_block_in_unsafe_fn`.

## Integration Points
`lib.rs` registers this file as `mod mem;`. The tests are standalone, but they depend on the same unstable test-crate configuration as the rest of the core suite.

## Risks
The `transmute` checks are tightly coupled to internal layout assumptions and use a private raw trait-object representation. Those tests are intentionally low-level and may need updates if the underlying representation changes. Pointer-width assertions are also inherently target-dependent.

## Test/Build Signals
Signals are plain runtime assertions, guarded where needed by pointer-width `cfg`s. Build success also requires the raw trait-object feature used by the unsafe tests.
