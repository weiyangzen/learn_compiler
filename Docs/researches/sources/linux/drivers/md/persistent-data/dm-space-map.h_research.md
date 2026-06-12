# Research: sources/linux/drivers/md/persistent-data/dm-space-map.h

## Purpose
This header defines the generic space-map interface. A space map records block reference counts and provides allocation, refcount mutation, commit, root serialization, and optional threshold callbacks.

## Important APIs/data structures
`dm_sm_threshold_fn` is the callback type. `struct dm_space_map` is a vtable with methods for destroy, extend, block/free counts, get/set count, commit, range inc/dec, new block allocation, root sizing/copying, and threshold registration. Inline wrappers provide the public call surface.

## Control flow
Users call inline helpers, which dispatch through the concrete implementation's function pointers. New block allocation increments the returned block. Extend does not make new space allocatable until commit, preserving transaction semantics.

## Dependencies
It depends on `dm-block-manager.h` for `dm_block_t`.

## Integration points
The transaction manager uses this interface for all metadata block reference counting. Disk and metadata variants provide concrete implementations.

## Risks
Implementations must preserve rollback semantics by not allocating blocks newly freed in the current transaction. Callers must commit before relying on extensions. Threshold registration may be unsupported and return `-EINVAL`.

## Test/build signals
Compile-time signals include all implementations satisfying the vtable. Runtime tests should exercise every wrapper, unsupported threshold registration, extend/commit semantics, allocation refcount increments, and root-copy length handling.
