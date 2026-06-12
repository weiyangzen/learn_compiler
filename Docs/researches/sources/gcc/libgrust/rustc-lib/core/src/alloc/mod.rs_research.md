# Research: sources/gcc/libgrust/rustc-lib/core/src/alloc/mod.rs

## Purpose
This module defines core allocation interfaces for `libcore`: the `AllocError` error type and the unsafe `AllocRef` trait. It also re-exports `GlobalAlloc`, `Layout`, and `LayoutErr`, so it acts as the public bridge between low-level layout descriptions and allocator implementations.

## Important APIs/Data Structures
- `AllocError` is the canonical failure value for allocator APIs and implements `fmt::Display` with a fixed message.
- `AllocRef` is the main abstraction. Required operations are `alloc` and `dealloc`; defaulted operations are `alloc_zeroed`, `grow`, `grow_zeroed`, `shrink`, and `by_ref`.
- All allocation results use `NonNull<[u8]>`, which couples the base pointer with the allocator-reported usable length.
- The module depends on `Layout` contracts for size/alignment validity and on `ptr::copy_nonoverlapping` for default reallocation behavior.

## Control Flow
- `alloc_zeroed` delegates to `alloc`, then zero-fills the returned block with `write_bytes`.
- `grow` and `shrink` are fallback implementations: allocate a new block, copy the relevant byte range, then deallocate the old block.
- `grow_zeroed` follows the same pattern as `grow`, but allocates the replacement block with `alloc_zeroed` so newly added capacity starts zeroed.
- `by_ref` is a simple adapter, and the blanket `unsafe impl AllocRef for &A` forwards every method call through a shared reference.

## Dependencies
- Internal dependencies are `crate::fmt` and `crate::ptr::{self, NonNull}`.
- Publicly re-exported submodules are `global` and `layout`.
- The trait documentation relies heavily on `Layout` invariants, so callers and implementors are expected to understand that module’s size/alignment rules.

## Integration Points
- Consumers elsewhere in the Rust core/alloc ecosystem use this trait to request raw byte storage without hard-coding a specific allocator.
- The forwarding impl for `&A` lets APIs accept borrowed allocators without wrapping them manually.
- `GlobalAlloc` remains the parallel global-allocation interface; this module positions `AllocRef` as the more expressive API for zero-sized allocations and resizing.

## Risks
- The trait is `unsafe` because soundness depends on allocator implementations preserving allocation validity across moves/clones and honoring layout-fit requirements.
- The default `grow`/`shrink` paths assume the caller satisfies the old/new layout ordering requirements; violations would make the raw copy lengths wrong.
- Zero-sized allocations are explicitly allowed here, so implementors must normalize underlying allocators that return null or reject size zero.
- The copy-then-dealloc strategy may be correct but suboptimal for allocators that can resize in place; implementors should override when needed.

## Test/Build Signals
- The entire API surface is marked `#[unstable(feature = "allocator_api", issue = "32838")]`, except the re-exported stable `GlobalAlloc` and layout types.
- The file contains strong safety and semantic documentation but no inline unit tests; expected validation pressure comes from downstream allocator implementations and doc-level invariants.
- `debug_assert!` checks in `grow`, `grow_zeroed`, and `shrink` encode expected size monotonicity in debug builds.
