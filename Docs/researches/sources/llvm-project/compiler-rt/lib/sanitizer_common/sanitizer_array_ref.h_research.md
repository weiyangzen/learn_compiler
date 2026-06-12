# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_array_ref.h

## Purpose

This header provides `ArrayRef`, a lightweight non-owning view over contiguous immutable elements. It is a sanitizer-local equivalent of LLVM-style `ArrayRef` that avoids depending on the C++ standard library.

## Important APIs/Data Structures

`ArrayRef<T>` stores `begin_` and `end_` pointers. It can be constructed from pointer pairs, pointer plus length, C arrays, containers with `data()`/`size()`, or a single element. It exposes `data`, `begin`, `end`, `empty`, `size`, `equals`, `slice`, `drop_front`, `drop_back`, `take_front`, `take_back`, and `operator[]`. Equality operators delegate to `equals`.

## Control Flow

Most operations are simple pointer arithmetic. Slicing and indexing use `DCHECK` bounds checks. `equals` first compares lengths, then iterates element-by-element using `operator==`.

## Dependencies

The file includes `sanitizer_internal_defs.h` for `uptr` and debug-check macros. It does not depend on allocator or STL facilities.

## Integration Points

`ArrayRef` is useful for sanitizer APIs that need to pass spans of data without ownership transfer or heap allocation. It integrates naturally with sanitizer vectors, fixed arrays, and other small containers exposing `data` and `size`.

## Risks

The view does not own data and should not be stored beyond the source buffer lifetime. The container constructor assumes `src.data()` and `src.size()` are valid and consistent. `data()` returns null for an empty view, while `begin()` returns the stored begin pointer, so callers must use the intended accessor.

## Test/Build Signals

Signals include compile tests for supported constructors, unit tests for slicing and equality, debug builds that exercise bounds checks, and sanitizer runtime builds that avoid standard library span dependencies.
