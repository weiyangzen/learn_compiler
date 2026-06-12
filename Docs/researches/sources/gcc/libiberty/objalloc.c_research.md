# Research: sources/gcc/libiberty/objalloc.c

## Purpose
Implements an arena-style allocator optimized for many object allocations with coarse rollback/free semantics.

## Important APIs/Data Structures
Exports `objalloc_create`, `_objalloc_alloc`, `objalloc_free`, and `objalloc_free_block`. The core structures are `struct objalloc` from `objalloc.h` and the internal `struct objalloc_chunk`, which links arena chunks and distinguishes small-object chunks from big-object standalone chunks via `current_ptr`.

## Control Flow
Creation allocates one initial small-object chunk. Allocation rounds sizes up to alignment, serves small requests from the current chunk when possible, allocates dedicated big chunks for requests above `BIG_REQUEST`, or allocates a fresh small chunk and retries; `objalloc_free_block` walks chunk links to roll back allocations to a chosen block boundary.

## Dependencies
Depends on `objalloc.h`, `config.h`, standard allocation APIs, and alignment macros such as `OBJALLOC_ALIGN`.

## Integration Points
This is useful for compiler-style workloads where many short-lived objects can be bulk-freed together or rewound to checkpoints without per-object frees.

## Risks
The rollback logic in `objalloc_free_block` is subtle and assumes the caller passes a block that actually came from the arena. Misuse leads to `abort` or memory corruption, and individual object destructors are impossible because the arena tracks raw storage only.

## Test/Build Signals
There are no embedded tests. Useful validation should cover mixed small/big allocations, zero-sized requests, rollback to both small and large blocks, and full arena teardown.
