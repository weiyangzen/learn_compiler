# Research: sources/llvm-project/libc/src/__support/GPU/allocator.cpp

## Purpose
Implements a parallel GPU memory allocator using 2 MiB slabs, per-chunk bitfields, lane-cooperative allocation, a small slab cache, and RPC-backed system allocation/free.

## Important APIs/Data Structures
Public APIs are `gpu::allocate`, `gpu::deallocate`, `gpu::reallocate`, and `gpu::aligned_allocate`. Internal structures include `Slab`, `Slab::Header`, `GuardPtr`, `GuardPtr::RefCounter`, global `FixedBuffer<Slab *, CACHED_SLABS> slab_cache`, `slots[ARRAY_SIZE]`, and per-size `indices`.

## Control Flow
Small allocations are rounded to a permitted chunk size and assigned to a slab found by `find_slab`; lanes with matching chunk sizes cooperate using ballots, shuffles, and atomics. A `GuardPtr` lazily creates or reuses a slab, reference-counts active lanes, and may return idle slabs to cache or RPC free. `Slab::allocate` randomly walks bitfields and atomically claims free bits. Large allocations go directly through RPC with slab alignment. Deallocation distinguishes direct allocations by 2 MiB alignment, otherwise clears the slab bit and releases the slot lock.

## Dependencies
It depends on libc algorithm/atomic/bit/new helpers, GPU fixedbuffer and utils, RPC client, sleep, and `inline_memcpy`.

## Integration Points
The allocator is the backing implementation for GPU libc allocation routines. It communicates with the host/runtime through RPC opcodes `LIBC_MALLOC` and `LIBC_FREE`.

## Risks
The allocator relies on 2 MiB alignment to distinguish slab and direct allocations. Memory order is mostly relaxed with explicit fences, so races in slab publication/reclamation are high risk. `aligned_allocate` can return an interior aligned pointer, and deallocation depends on rounding that pointer down to the slab boundary. Internal fragmentation is intentionally high. Out-of-memory uses sentinel values that must not escape as valid pointers.

## Test/Build Signals
Tests should include high parallel contention, mixed sizes, frees and reuse, slab reclamation cache pressure, direct large allocations, alignment requests, realloc growth/failure, zero-size allocation, and RPC failure. GPU lane-size variants and sanitizer-like race checks are valuable.
