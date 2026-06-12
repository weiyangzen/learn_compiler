# Research: sources/linux/include/linux/generic-radix-tree.h

## Purpose
This header implements the typed generic radix tree abstraction, a sparse array storing fixed-size objects in radix-indexed pages. It gives callers type-safe macros for lookup, allocation, iteration, reverse iteration, preallocation, and cleanup.

## Important APIs/Data Structures
`GENRADIX(_type)` and `DEFINE_GENRADIX()` declare typed trees. `struct __genradix` stores the encoded root, `struct genradix_node` stores child pointers or leaf data, and `struct genradix_iter` tracks iteration offset and index. Core APIs/macros include `genradix_init()`, `genradix_free()`, `genradix_ptr()`, `genradix_ptr_alloc()`, preallocated variants, `genradix_for_each()`, `genradix_for_each_reverse()`, and `genradix_prealloc()`.

## Control Flow
Indexes are converted to byte offsets using object size. Lookup walks from encoded root depth through child arrays until reaching a data leaf. Allocation first tries inline lookup and falls back to `__genradix_ptr_alloc()`. Iteration peeks for the next populated page and advances offsets while handling non-power-of-two object sizes.

## Dependencies
The header depends on page sizing, bug/build checks, limits, log2/math helpers, slab allocation, types, and GFP flags.

## Integration Points
Subsystems needing simple sparse arrays can embed typed genradix instances. The implementation integrates with slab allocation for internal nodes and uses GFP masks supplied by callers.

## Risks
Stored object size must not exceed `GENRADIX_NODE_SIZE`. The root encodes depth in low pointer bits, so alignment assumptions matter. Entries in allocated pages may appear zero-initialized even if never explicitly allocated.

## Test/Build Signals
Compile type-varied users, including non-power-of-two object sizes. Runtime signals include lookup miss, allocation success/failure, preallocation, forward/reverse iteration, large index depth growth, and cleanup reinitialization.
