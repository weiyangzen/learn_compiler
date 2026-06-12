# Research: sources/linux/rust/kernel/alloc.rs

## Purpose
This module is the public root of the Rust kernel allocation infrastructure. It exposes allocator-backed box/vector types, allocation flags, NUMA node handling, and the unsafe `Allocator` trait used by concrete kernel allocators.

## Important APIs/Data Structures
It exports `allocator`, `kbox`, `kvec`, and `layout` submodules and re-exports `Box`, `KBox`, `VBox`, `KVBox`, `Vec`, `KVec`, `VVec`, `KVVec`, and `IntoIter`. `AllocError` represents allocation failure. `Flags` wraps raw GFP flags and supports bit operations. The `flags` module provides `GFP_KERNEL`, `GFP_ATOMIC`, `GFP_NOWAIT`, `GFP_KERNEL_ACCOUNT`, `__GFP_ZERO`, `__GFP_HIGHMEM`, and `__GFP_NOWARN`. `NumaNode` validates node IDs and provides `NO_NODE`. The unsafe `Allocator` trait defines `MIN_ALIGN`, `alloc()`, `realloc()`, and `free()`.

## Control Flow
Callers combine `Flags`, optionally construct a `NumaNode`, and invoke allocator-backed collection constructors. `Allocator::alloc()` delegates to `realloc(None, ...)`; `Allocator::free()` delegates to `realloc(Some(ptr), zero-sized layout, ...)`. `NumaNode::new()` rejects negative or out-of-range nodes before allocation reaches C.

## Dependencies
It depends on `crate::bindings` constants, `crate::error::{code::EINVAL, Result}`, `core::alloc::Layout`, and `core::ptr::NonNull`. Concrete allocator implementations live in child modules and call generated C bindings.

## Integration Points
Higher-level Rust containers and driver code use this module for fallible kernel memory allocation. Its flags mirror kernel GFP semantics, and its allocator trait is implemented by `Kmalloc`, `Vmalloc`, and `KVmalloc` in `allocator.rs`.

## Risks
`Allocator` is unsafe because implementers must preserve allocation validity, layout matching, alignment, and realloc/free semantics. Passing wrong old layouts or mixing allocators can cause memory corruption. GFP flag misuse can sleep in atomic context or fail unexpectedly. NUMA validation depends on `MAX_NUMNODES` assumptions.

## Test/Build Signals
Build signals are successful compilation of allocator-backed containers and their users. Runtime/unit signals come from allocator KUnit tests in child modules and from allocation failure paths returning `AllocError` rather than panicking.
