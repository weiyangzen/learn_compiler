# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/index.rs

## Purpose
This file defines the `Index` and `IndexMut` traits, the overloadable interfaces behind `container[idx]` in immutable and mutable contexts.

## Important APIs/data structures
- `trait Index<Idx: ?Sized>` with associated `Output` and method `index(&self, idx) -> &Output`.
- `trait IndexMut<Idx: ?Sized>: Index<Idx>` with method `index_mut(&mut self, idx) -> &mut Output`.
- Lang items `index` and `index_mut`.
- `#[track_caller]` on both trait methods to preserve call-site information in panic paths.
- `rustc_on_unimplemented` diagnostics, including special guidance for string indexing.

## Control flow
- The file itself contains only trait declarations; actual indexing logic is supplied by downstream impls.
- The docs clarify desugaring:
  - immutable `container[index]` behaves like `*container.index(index)`
  - mutable `container[index] = ...` behaves like `*container.index_mut(index)`

## Dependencies
- Compiler operator/indexing desugaring via lang items.
- Trait implementations elsewhere, especially slice/string/container types.
- `track_caller` support to improve panic diagnostics when index operations fail.

## Integration points
- Re-exported by `ops/mod.rs`.
- Used pervasively by slices, arrays, strings, collections, and custom container types.
- Strongly coupled with range types in `ops/range.rs`, since many standard indexing impls take range values as the index parameter.

## Risks
- Incorrect impls can violate aliasing or bounds expectations by returning invalid references.
- Indexing ergonomics often hide panics; `track_caller` helps, but downstream impl behavior remains critical.
- String indexing diagnostics are intentionally customized because byte indexing into UTF-8 strings is a common user error.

## Test/build signals
- The file includes substantial examples for both read-only and mutable indexing.
- There is no inline test module; correctness depends on downstream type impls and wide use in slice/collection indexing.
- Stable lang-item status indicates a mature, compatibility-sensitive interface.
