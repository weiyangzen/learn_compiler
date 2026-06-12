# Research: sources/linux/fs/nilfs2/bmap.h

## Purpose
`bmap.h` declares NILFS2's common block mapping abstraction. It defines the operation-table interface used by direct and btree mappings, the in-memory bmap state, pointer allocation helpers, dirty-state helpers, map-size thresholds, and public APIs for lookup, mutation, persistence, segment assignment, and garbage collection.

## Important APIs/Data Structures
- `NILFS_BMAP_INVALID_PTR`, `NILFS_BMAP_SIZE`, `NILFS_BMAP_KEY_BIT`, `NILFS_BMAP_NEW_PTR_INIT`, `NILFS_BMAP_LARGE`, and threshold macros describe raw map layout and direct/btree conversion limits.
- `union nilfs_bmap_ptr_req` stores either a raw pointer or a persistent allocator request for DAT-backed pointers.
- `struct nilfs_bmap_stats` records block-count deltas.
- `struct nilfs_bmap_operations` defines callbacks for lookup, contiguous lookup, insert, delete, clear, dirty propagation, dirty-buffer collection, assignment, marking, seek, last-key lookup, conversion checks, and data gathering.
- `struct nilfs_bmap` contains raw on-disk map data, a read/write semaphore, owner inode, operation table, allocation hints, pointer type, state flags, and child-count geometry.
- `struct nilfs_bmap_store` snapshots raw map data, allocation hints, and dirty state.
- Inline helpers wrap DAT pointer prepare/commit/abort/end flows and dirty-state checks.

## Control Flow
The owner inode initializes a `struct nilfs_bmap` from raw inode data. Public APIs in `bmap.c` take the semaphore and dispatch into `b_ops`. Pointer allocation helpers either call DAT allocator functions for virtual block pointers or synthesize physical-style pointers from `b_last_allocated_ptr`. Dirty-state helpers assume the caller already holds the bmap semaphore.

## Dependencies
The header includes Linux types, filesystem and buffer-head types, NILFS on-disk definitions, `alloc.h`, and `dat.h`. It depends on direct-map and btree constants through included headers or compilation units that include them, and it uses DAT allocation APIs for virtual block number lifecycle.

## Integration Points
- `bmap.c` implements the public API and uses the operation table.
- Direct and btree mapping implementations install `struct nilfs_bmap_operations` instances that satisfy this interface.
- DAT integration is embedded in pointer allocation helpers and `nilfs_bmap_get_dat`.
- Segment construction and garbage collection use assign, mark, dirty-buffer lookup, save/restore, and target-selection helpers.
- Persistent allocator code includes this header indirectly for capacity counting through `nilfs_bmap_last_key`.

## Risks
- `struct nilfs_bmap_operations` callbacks have different locking expectations; callers must respect the common wrapper's semaphore discipline.
- Pointer type determines whether DAT operations are used. Misclassifying DAT, metadata, file, or GC bmaps can allocate or translate the wrong pointer kind.
- Inline pointer allocation rollback decrements `b_last_allocated_ptr` only for non-DAT pointers; mismatched prepare/abort/commit paths can corrupt allocation hints.
- Dirty helpers require the semaphore to be locked but do not enforce that at runtime.
- Conversion threshold macros must match direct and btree implementation limits.

## Test/Build Signals
- Header build coverage comes from NILFS2 bmap, direct, btree, DAT, segment, and metadata users.
- Runtime validation should cover all pointer types: physical DAT bmap, single-version virtual metadata bmaps, multi-version file/ifile bmaps, and GC bmaps with pointer operations disabled.
- Static checks should focus on operation table completeness, prepare/commit/abort pairing, and semaphore-held dirty-state updates.
