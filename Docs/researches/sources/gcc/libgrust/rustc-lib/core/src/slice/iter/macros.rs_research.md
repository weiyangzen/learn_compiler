# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/iter/macros.rs

## Purpose
This file contains the macro-generated implementation core for slice iterators, primarily `Iter` and `IterMut`, plus forwarding helpers for split-count iterators. Its purpose is to share performance-critical logic while preserving separate immutable and mutable iterator types.

## Important APIs/data structures
- `is_empty!($self)` checks iterator exhaustion by comparing the encoded start and end pointers.
- `len!($self)` computes the remaining length, with distinct logic for zero-sized and non-zero-sized element types.
- `iterator! { ... }` expands into:
  - internal helper methods `make_slice`, `post_inc_start`, `pre_dec_end`
  - `ExactSizeIterator`, `Iterator`, `DoubleEndedIterator`, `FusedIterator`, `TrustedLen` impls
  - optimized overrides for `next`, `nth`, `position`, `rposition`, `find`, `find_map`, `all`, `any`, `for_each`, and unchecked indexed access
- `forward_iterator!` generates thin `Iterator` and `FusedIterator` impls for wrappers like `SplitN` and `RSplitN`.

## Control flow
- `len!` branches on `size_of::<T>() == 0`:
  - for ZSTs, remaining length is derived from wrapped pointer arithmetic
  - otherwise, it computes byte distance between `ptr` and `end`, then exact-divides by element size
- `iterator!` expands `next` and `next_back` into:
  - non-null assumptions for optimization
  - emptiness checks
  - unchecked pointer movement helpers when elements remain
- `nth` and `nth_back` either empty the iterator when skipping past the end or move the start/end pointer by the requested offset and then return the next element.
- Search-like methods (`position`, `rposition`, `find`, `find_map`, `all`, `any`) use simple loops rather than default trait implementations to reduce generated LLVM IR and compile time.
- `__iterator_get_unchecked` returns a direct pointer-derived reference and depends on caller guarantees about uniqueness and bounds.

## Dependencies
- Depends on surrounding module imports made available at expansion sites:
  - `mem`
  - `NonNull`
  - `from_raw_parts`
  - `TrustedLen`, `FusedIterator`
  - intrinsics `assume`, `exact_div`, `unchecked_sub`
- The macros are tightly coupled to the field layout of `Iter` and `IterMut` (`ptr`, `end`) in `slice/iter.rs`.

## Integration points
- `slice/iter.rs` uses `iterator!` to define both `Iter` and `IterMut` from one template.
- `forward_iterator!` is used by limited-split iterator wrappers to delegate to an internal `GenericSplitN`.
- These macros are a central performance integration point: they encode low-level assumptions the compiler can optimize aggressively across the entire slice iterator family.

## Risks
- The macros rely on structural conventions rather than typed interfaces; changing iterator field names or invariants in `slice/iter.rs` would silently break expansions.
- ZST handling is intentionally non-obvious and easy to regress because pointer values are repurposed to encode remaining length.
- Use of unchecked intrinsics and raw-pointer arithmetic means any incorrect assumption about ordering, alignment, or offset range could produce UB at scale.
- Because behavior is generated, debugging iterator regressions often requires reasoning about both macro logic and expansion context.

## Test/build signals
- Comments explicitly mention codegen-sensitive tests such as `codegen/slice-position-bounds-check`, so this file has known optimizer-facing regression coverage.
- The file exists purely for performance and correctness sharing, which implies broad indirect coverage through all slice iterator tests even though there are no local tests here.
