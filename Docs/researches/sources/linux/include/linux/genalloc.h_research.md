# Research: sources/linux/include/linux/genalloc.h

## Purpose
This header defines the generic special-purpose memory pool allocator. It is used for memory not managed by normal kmalloc/free paths, such as device SRAM, uncached regions, DMA pools, or preallocated memory that must be allocated safely in constrained contexts.

## Important APIs/Data Structures
`struct gen_pool` stores a chunk list, minimum allocation order, allocation algorithm, private data, and name. `struct gen_pool_chunk` describes an address range, physical base, owner pointer, availability counter, and bitmap. `genpool_algo_t` is the pluggable bitmap search algorithm type. APIs include create/destroy, add memory, virt-to-phys translation, owner-aware allocation/free, DMA allocation/zallocation helpers, chunk iteration, availability/size queries, algorithm selection, predefined first-fit/fixed/align/best-fit algorithms, devm creation, and OF lookup.

## Control Flow
Users create a pool, add one or more chunks, optionally select an algorithm, allocate ranges by bitmap search and atomic updates, and free by returning bits to the chunk. New chunk addition still requires locking; steady-state allocation can be lockless if enough memory is already present.

## Dependencies
The header depends on spinlock types, atomic operations, device and device-tree forward declarations, DMA address types, and NMI-safe `cmpxchg` assumptions for special contexts.

## Integration Points
Device drivers, platform memory providers, and OF-described memory pools use this interface. Devres integration supports automatic pool cleanup.

## Risks
NMI-safety depends on architecture `cmpxchg`; users requiring NMI allocation must depend on the correct config. Extreme contention can livelock. Address, size, and alignment must respect `min_alloc_order` and chosen algorithm constraints.

## Test/Build Signals
Build with `CONFIG_OF` and without it. Runtime signals include allocation/free accounting, owner retrieval, DMA address conversion, alignment algorithms, chunk iteration, and exhaustion behavior under concurrent allocation.
