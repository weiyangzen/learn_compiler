# Research: sources/gcc/libgrust/rustc-lib/stdarch/examples/wasm.rs

## Purpose
This example implements a tiny page-based slab allocator for wasm using core wasm memory intrinsics.

## Important APIs/Data Structures
- Global freelist head `static mut HEAD: *mut *mut u8`.
- Exported functions `page_alloc`, `page_free`, and `memory_used`.
- Helper `page_size() -> u32`.

## Control Flow
`page_alloc` first checks the freelist. If a page is available, it pops the head and returns it. Otherwise it calls `memory_grow(0, 1)` to request one additional wasm memory page, returning null on failure or the base address of the new page on success. `page_free` pushes a page back onto the freelist by storing the old head pointer in the freed page itself. `memory_used` multiplies the wasm page size by `memory_size(0)`.

## Dependencies
- `core_arch::arch::wasm32::*`.
- `std::ptr`.

## Integration Points
This file demonstrates direct use of wasm intrinsics exported by `core_arch`. It is configured as a `cdylib` example in the manifest, making it suitable for embedding into a wasm host environment.

## Risks
- Uses `static mut` and raw pointers with no synchronization.
- Reuses page memory to store freelist links, so callers must only free whole pages allocated by this allocator.
- Only valid on `wasm32`.

## Test/Build Signals
The crate-level `#![cfg(target_arch = "wasm32")]` and `#![feature(stdsimd)]` attributes make the build requirements explicit; there are no embedded tests.
