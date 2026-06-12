# Research: sources/gcc/libgrust/rustc-lib/core/tests/alloc.rs

## Purpose
This test file validates that selected `core::alloc::Layout` APIs are usable in constant contexts and that `Layout::dangling` produces the expected non-null aligned pointer value.

## Important APIs/data structures
- `core::alloc::Layout`.
- `Layout::from_size_align_unchecked`.
- `Layout::dangling`.
- `core::ptr::NonNull<u8>`.
- Constants `SIZE`, `ALIGN`, `LAYOUT`, and `DANGLING`.

## Control flow
- The single test defines compile-time constants for size, alignment, layout, and dangling pointer.
- Runtime assertions then verify `size()`, `align()`, and that `dangling()` matches `NonNull::new(ALIGN as *mut u8)`.

## Dependencies
- Depends directly on `core::alloc` and `core::ptr`.
- Uses `unsafe` only for constructing a `Layout` without validation, with safe assertions afterward.

## Integration points
- Covers the const-evaluable surface of allocation metadata, which downstream allocators and container code rely on even inside `core`.
- Confirms pointer-production behavior that other low-level code may assume for zero-allocation placeholders.

## Risks
- The test assumes `dangling()` for this layout resolves to the alignment value cast as a pointer; implementation changes could invalidate that representation even if alignment guarantees remain.
- `from_size_align_unchecked` bypasses invariants, so the test only makes sense because the chosen constants are valid.

## Test/build signals
- Strong signal that these APIs are intended to work in `const` items.
- No broader harness logic appears here; the test is a focused regression check.
