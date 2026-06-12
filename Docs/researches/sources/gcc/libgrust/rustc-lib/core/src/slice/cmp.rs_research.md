# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/cmp.rs

## Purpose
This file implements equality, ordering, and containment-related specialization for slices. Its main job is to provide lexicographic behavior for `[T]` while exploiting fast paths such as pointer equality, `memcmp` for bytewise-comparable types, and `memchr` for byte membership checks.

## Important APIs/data structures
- Public trait impls for slices:
  - `PartialEq<[B]> for [A]`
  - `Eq for [T]`
  - `Ord for [T]`
  - `PartialOrd for [T]`
- Internal specialization traits:
  - `SlicePartialEq<B>`
  - `SlicePartialOrd`
  - `SliceOrd`
  - `AlwaysApplicableOrd`
  - `MarkerEq<T>`
  - `BytewiseEquality<T>`
  - `pub(super) trait SliceContains`
- FFI binding:
  - `extern "C" fn memcmp(...) -> i32`
- Specialized membership impls:
  - generic `SliceContains` via iteration
  - `u8` via `memchr::memchr`
  - `i8` via byte reinterpretation plus `memchr`

## Control flow
- Equality specialization proceeds in tiers:
  - generic path checks length and then zips elements
  - `MarkerEq` path adds an equal-pointer fast return
  - `BytewiseEquality` path adds a `memcmp` fast path after length and pointer checks
- Ordering is lexicographic:
  - generic `SliceOrd` and `SlicePartialOrd` compare the common prefix, then compare lengths
  - `u8` uses `memcmp` over the shared prefix, then falls back to length if equal
- `SliceContains` branches by element type:
  - generic types use `iter().any`
  - bytes use `memchr`
  - signed bytes reinterpret the slice as `u8` and reuse `memchr`

## Dependencies
- Uses `crate::cmp` and `Ordering`.
- Uses `crate::mem` for `size_of_val`.
- Uses sibling slice helpers `super::from_raw_parts` and `super::memchr`.
- Depends on pointer method `guaranteed_eq` for an equality fast path.
- Depends on specialization-related internal attributes like `#[rustc_specialization_trait]` and `#[rustc_unsafe_specialization_marker]`.

## Integration points
- This file provides the behavior behind fundamental slice comparisons across the language and standard library.
- `memcmp` and `memchr` integration connect pure Rust slice traits to optimized libc-style byte operations.
- The specialization traits are internal scaffolding that let the compiler generate faster implementations for primitive and bytewise-safe element types without changing the public trait contracts.

## Risks
- Bytewise equality is only sound for types whose memory representation fully determines equality; the `BytewiseEquality` marker must remain tightly controlled.
- The commented-out `Ord`-based `PartialOrd` specialization is explicitly noted as unsound, which is a strong signal that this area is easy to get wrong.
- The `i8` containment fast path depends on layout equivalence with `u8`; the safety comment is correct, but any future representation assumptions would need scrutiny.
- FFI dependence on `memcmp` means behavior and performance are target/libc-sensitive, though semantically straightforward.

## Test/build signals
- Public slice comparison traits are stable core behavior and likely heavily covered across standard-library and compiler test suites.
- The presence of specialization-only internal traits and soundness comments indicates this file is regression-prone and probably covered by dedicated tests for optimized and generic paths.
- No inline tests are present in the file itself.
