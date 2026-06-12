# Research: sources/gcc/libgrust/rustc-lib/core/src/alloc/layout.rs

## Purpose
Implementation of `Layout` and `LayoutErr`, the core memory-layout descriptor used by allocators and low-level data-structure code.

## Important APIs/Data Structures
Defines `Layout { size_, align_ }`, helpers like `size_align`, constructor methods `from_size_align`, `from_size_align_unchecked`, `new`, `for_value`, `for_value_raw`, `dangling`, alignment and padding helpers, `repeat`, `extend`, array construction, and `LayoutErr`.

## Control Flow
The file validates alignments and overflow, computes padded sizes with wrapping arithmetic where appropriate, composes layouts for arrays and struct-like records, and exposes both checked and unchecked constructors for allocator-facing code paths.

## Dependencies
Depends on `crate::cmp`, `crate::fmt`, `crate::mem`, `crate::num::NonZeroUsize`, and `crate::ptr::NonNull`.

## Integration Points
Integrates with allocator traits such as `GlobalAlloc`, collection internals, and any code needing precise size and alignment composition.

## Risks
The unchecked constructors and raw-pointer size queries are powerful but dangerous; misuse can create layouts that later cause allocator UB, and several methods rely on subtle overflow reasoning that is easy to misunderstand.

## Test/Build Signals
Build signals are extensive stability and feature attributes, examples in documentation, and broad API surface, but correctness is validated elsewhere rather than by inline tests here.
