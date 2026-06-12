# Research: sources/linux/rust/kernel/gpu/buddy.rs

## Purpose
This file wraps the C GPU buddy allocator in Rust. It provides a locked, reference-counted allocator object and an RAII owner for allocated block lists, giving Rust GPU code safe-ish access to binary buddy allocations over a contiguous address space.

## Important APIs and Data Structures
- `pub enum GpuBuddyAllocMode` selects simple, range-constrained, or top-down allocation.
- `GpuBuddyAllocFlags` and `GpuBuddyAllocFlag` are generated via `impl_flags!` for modifiers such as contiguous, clear, and trim-disable.
- `pub struct GpuBuddyParams` carries base offset, total size, and chunk size.
- `struct GpuBuddyInner` owns the initialized C `gpu_buddy`, a `Mutex<()>`, and cached parameters.
- `pub struct GpuBuddy(Arc<GpuBuddyInner>)` is the cloneable allocator handle.
- `GpuBuddy::new`, `base_offset`, `chunk_size`, `size`, `avail`, and `alloc_blocks` are the main public APIs.
- `pub struct AllocatedBlocks` owns a C list of allocated `gpu_buddy_block` objects and frees them on drop.
- `AllocatedBlocks::iter` returns `AllocatedBlock` values with absolute offset, order, and size.

## Control Flow
`GpuBuddy::new` pin-initializes `GpuBuddyInner`, calling `gpu_buddy_init` and setting up a mutex. Allocation clones the inner `Arc`, initializes an empty C list, validates non-empty range mode, locks the allocator, and calls `gpu_buddy_alloc_blocks`. Drop of `AllocatedBlocks` locks the same allocator and frees the list. Drop of `GpuBuddyInner` finalizes the C allocator once all references and allocations are gone.

## Dependencies
The module depends on C GPU buddy bindings, `Arc`, `Mutex`, `PinInit`, `Opaque`, `Alignment`, `CListHead`, `clist_create!`, `to_result`, and the local `impl_flags!` macro. The allocator relies on the C API's list layout for `gpu_buddy_block.__bindgen_anon_1.link`.

## Integration Points
Rust GPU drivers can use this for VRAM or device address-space allocation. It integrates with `kernel::io`-style physical address handling indirectly through offsets and with C list interop through `CListHead`. The `gpu.rs` module exposes it only under `CONFIG_GPU_BUDDY`.

## Risks
The lock is external to the C allocator and must cover every C operation; any future method must follow this pattern. `AllocatedBlocks::is_empty` uses `is_linked`, so semantics depend on the list head being initialized exactly like C expects. Iteration assumes the list is not concurrently modified while borrowed. Size calculation shifts chunk size by block order and assumes no overflow for valid C state.

## Test/Build Signals
The module-level doctests cover basic, top-down, fragmented, and contiguous-failure allocations. Build signals include C binding availability, `CONFIG_GPU_BUDDY`, pin-init correctness, and successful list offset calculation in `clist_create!`.
