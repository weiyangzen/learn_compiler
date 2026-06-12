# Research: sources/gcc/libgomp/basic-allocator.c

## Purpose
This file is a template for a compact heap allocator intended for small low-latency memories where metadata must live inside the managed heap and space efficiency matters more than asymptotic speed.

## Important APIs/Data Structures
The template exports prefix-specialized `init`, `alloc`, `calloc`, `free`, and `realloc` functions once `BASIC_ALLOC_PREFIX` is defined. The key data structure is `heapdesc`, a pair of 32-bit `offset` and `size` values that describe free-list entries inside the heap itself.

## Control Flow
The allocator stores the free-list head at the start of the heap, uses `0xffffffff` in `offset` as a lock sentinel, and performs first-fit allocation by walking the ordered free chain. `free` reinserts and coalesces adjacent blocks, while `realloc` first tries in-place shrink/extend under the same lock and only falls back to allocate-copy-free if extension cannot be done in place.

## Dependencies
It depends on `libgomp.h`, atomics, and optional `BASIC_ALLOC_YIELD` customization for spin-wait behavior. No external heap metadata is required.

## Integration Points
Target allocators such as `config/gcn/allocator.c` include this file with a target-specific prefix and yield primitive. That makes it a reusable building block for device-side low-latency memory spaces.

## Risks
The allocator assumes a maximum addressable heap expressible through 32-bit offsets and uses busy-wait locking. Corruption of in-heap descriptors or incorrect size/alignment bookkeeping would damage the entire free chain.

## Test/Build Signals
Signals include successful prefix instantiation, correct coalescing under alloc/free/realloc workloads, and stable behavior when many threads contend for the low-latency heap lock.
