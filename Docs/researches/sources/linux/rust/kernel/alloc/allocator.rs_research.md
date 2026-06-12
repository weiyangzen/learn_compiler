# Research: sources/linux/rust/kernel/alloc/allocator.rs

## Purpose
This module implements concrete Rust allocators backed by Linux kernel memory allocators: physically contiguous `Kmalloc`, virtually contiguous `Vmalloc`, and fallback `KVmalloc`.

## Important APIs/Data Structures
`Kmalloc`, `Vmalloc`, and `KVmalloc` are zero-sized allocator marker types implementing the unsafe `Allocator` trait. `ReallocFunc` wraps C realloc-style functions `krealloc_node_align`, `vrealloc_node_align`, and `kvrealloc_node_align`. `Kmalloc::aligned_layout()` pads layouts to satisfy slab alignment. `Vmalloc::to_page()` maps a vmalloc pointer to `page::BorrowedPage`. The module re-exports `VmallocPageIter` from `iter.rs`.

## Control Flow
All allocator implementations route through `ReallocFunc::call()`. It maps `None` to NULL for allocation, handles zero-sized old layouts, calls the selected C realloc function with size, alignment, GFP flags, and NUMA node, then returns a `NonNull<[u8]>` slice or `AllocError`. `Kmalloc` and `KVmalloc` first pad layouts for kmalloc-compatible alignment; `Vmalloc` keeps page-level semantics and can convert valid vmalloc addresses to pages.

## Dependencies
It depends on `super::Flags`, `crate::alloc::{AllocError, Allocator, NumaNode}`, generated `bindings`, `crate::page`, and `core` layout/pointer primitives. The backing C wrappers are provided by `rust/helpers/slab.c` and `rust/helpers/vmalloc.c` through generated bindings.

## Integration Points
`Box`, `Vec`, and other allocation-backed Rust kernel types select these allocators through generic parameters and aliases. `Vmalloc::to_page()` integrates with page-level APIs and the `AsPageIter` support in `kbox.rs`.

## Risks
The safety boundary is strict: callers must pass pointers from the same allocator with the exact old layout. `Kmalloc`/`KVmalloc` layout padding must remain consistent with slab allocation guarantees. Zero-sized allocations use dangling aligned pointers and must never be freed as real allocations. `Vmalloc::to_page()` requires valid vmalloc memory for the full borrowed lifetime.

## Test/Build Signals
The file includes KUnit Rust tests under `#[macros::kunit_tests(rust_allocator)]` that check alignment for `Kmalloc`, `Vmalloc`, and `KVmalloc`, including large alignment cases. Build signals also include successful linkage to `krealloc_node_align`, `vrealloc_node_align`, and `kvrealloc_node_align` helper bindings.
