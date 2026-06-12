# Research: sources/gcc/libgrust/rustc-lib/core/src/alloc/global.rs

## Purpose
Definition of the unsafe `GlobalAlloc` trait in vendored `core`, including default implementations for zeroed allocation and reallocation plus extensive contract documentation.

## Important APIs/Data Structures
Defines the `GlobalAlloc` trait with required methods `alloc` and `dealloc` and default methods `alloc_zeroed` and `realloc`.

## Control Flow
`alloc_zeroed` delegates to `alloc` then zero-fills successful allocations, while `realloc` constructs a new layout, allocates a new block, copies the minimum byte count, and deallocates the old block on success.

## Dependencies
Depends on `crate::alloc::Layout`, `crate::cmp`, and `crate::ptr`.

## Integration Points
Integrates as the fundamental allocator trait used by the standard library and by `#[global_allocator]` implementations.

## Risks
Safety contracts are central: callers and implementors must agree on layout correctness, non-zero sizes, and non-unwinding behavior, and the default `realloc` path can be inefficient compared with native allocator support.

## Test/Build Signals
Build signals are the stability attributes and rich documentation examples; there are no inline tests in the file itself.
