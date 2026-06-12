# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/adapters/mod.rs

## Purpose
This module is the main implementation hub for iterator adapters in `core`. It wires together submodules like `chain`, `flatten`, `fuse`, and `zip`, defines internal optimization traits such as `SourceIter`, and implements many of the standard adapters that sit between `Iterator` trait methods and concrete behavior.

## Important APIs/data structures
- Module structure: `mod chain`, `mod flatten`, `mod fuse`, `mod zip`, with public re-exports for `Chain`, `FlatMap`, `Flatten`, `Fuse`, `Zip`, and `TrustedRandomAccess`.
- `pub unsafe trait SourceIter` provides transitive access to a source iterator stage for inplace-iteration optimizations and source recovery after partial consumption.
- Concrete adapter structs in this file include `Rev`, `Copied`, `Cloned`, `Cycle`, `StepBy`, `Map`, `Filter`, `FilterMap`, `Enumerate`, `Peekable`, `SkipWhile`, `TakeWhile`, `MapWhile`, `Skip`, `Take`, `Scan`, and `Inspect`.
- A recurring pattern is helper closure constructors such as `map_fold`, `map_try_fold`, `filter_fold`, `filter_try_fold`, `filter_map_fold`, and `inspect_try_fold`, which let adapters override fold-based methods efficiently without materializing intermediate iterators.
- Many adapters implement internal traits like `TrustedLen`, `TrustedRandomAccess`, `SourceIter`, and `InPlaceIterable` to preserve optimization metadata through pipelines.

## Control flow
- The module begins by re-exporting submodule adapters, then defines `SourceIter` with a strict unsafe contract around stable source references inside adapter chains.
- Most adapter implementations follow the same control-flow pattern: `next` delegates to the underlying iterator plus local transformation state, while `try_fold`/`fold` and reverse-fold variants use closure adapters to fuse transformations directly into the upstream iterator's fold.
- Examples from inspected sections:
- `Rev` swaps forward and reverse traversal by forwarding `next` to `next_back` and vice versa.
- `Map` transforms items lazily in `next`, but also overrides fold methods so the mapping closure is fused into upstream traversal instead of incurring per-item adapter overhead.
- `Filter` delegates `next` to `iter.find`, reports a zero lower bound in `size_hint`, and uses specialized branchless `count` via `map(predicate as usize).sum()`.
- `Enumerate` tracks a running `usize` counter and carefully composes that counter into forward, reverse, and fold-based traversal.
- `Peekable` stores `peeked: Option<Option<I::Item>>` so it can cache both a real next item and a terminal `None`, ensuring repeated `peek` calls do not over-advance the input.
- Across the file, unsafe specialization hooks like `__iterator_get_unchecked` are only exposed when trait bounds prove the upstream iterator supports trusted random access.

## Dependencies
- Uses `crate::cmp`, `crate::fmt`, `crate::intrinsics`, and `crate::ops::{Add, AddAssign, ControlFlow, Try}`.
- Depends heavily on the parent iterator traits from `super`, especially `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, and `InPlaceIterable`.
- Uses `super::from_fn` to build certain adapters such as `StepBy`.
- Uses `zip::try_get_unchecked` for unchecked forwarding in adapters like `Map` and `Enumerate`.

## Integration points
- This file is the implementation layer behind many `Iterator` trait methods exposed through `iter/traits.rs` and re-exported by `iter/mod.rs`.
- The internal `SourceIter` and `InPlaceIterable` traits are designed for downstream collection-building and specialization code, not just ordinary consumer APIs.
- Re-exported adapter types here become the concrete return types users see in signatures and docs across the standard iterator ecosystem.
- The submodule adapters `Chain`, `Flatten`, `Fuse`, and `Zip` plug into the same optimization contracts defined here, especially `SourceIter`, `TrustedRandomAccess`, and `TrustedLen`.

## Risks
- This file mixes stable public adapter behavior with unstable internal optimization traits. Unsoundness in `SourceIter`, `TrustedRandomAccess` forwarding, or `InPlaceIterable` propagation could corrupt assumptions far away from the originating adapter.
- Several adapters intentionally optimize via custom `fold`/`try_fold` implementations. These must stay semantically equivalent to repeated `next` calls, including side-effect ordering and panic behavior.
- `Enumerate` explicitly notes possible `usize` overflow if more than `usize::MAX` elements are produced.
- `Peekable` and stateful adapters carry cached items or counters; incorrect cache invalidation would cause duplicated, skipped, or reordered outputs.
- This module is performance-critical. Small structural changes can affect optimizer visibility across many iterator chains.

## Test/build signals
- The file contains pervasive `#[stable]`, `#[unstable]`, `#[must_use]`, and `#[doc(hidden)]` attributes documenting API maturity and internal status.
- Rich doc comments and examples are embedded for many adapters, including behavioral edge cases such as `Peekable` caching and `Map` under `rev()`.
- No local `mod tests` block was observed in the inspected sections; validation appears to rely on broader iterator test suites plus the many documented examples.
