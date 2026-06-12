# Research: sources/linux/fs/xfs/scrub/iscan.h

## Purpose
`iscan.h` defines the live inode scanner state and public API used by scrub code that must walk all allocated inodes while tracking concurrent updates.

## Important APIs/Data Structures
`struct xchk_iscan` records the scrub context, lock, scan start, next cursor, optional `skip_ino`, last visited inode, operation state bits, iget retry timing, current batch base, skipped mask, and cached inode references. It defines aborted and trylock-AGI opstate bits plus helper accessors.

## Control Flow
Callers start a scan with timeout/retry parameters, optionally enable AGI trylock, repeatedly call `xchk_iscan_iter`, mark locked inodes visited, finish outstanding iter state, and tear down. Hook code calls `xchk_iscan_want_live_update` to decide whether a mutation must be applied to the caller's side structure.

## Dependencies
The header depends on XFS inode types, inobt free masks, mutexes, bit operations, and scrub context declarations available through users.

## Integration Points
Parent finding, inode repair ftype recovery, and any future live metadata rebuild can share this scanner. The API intentionally exposes only mutation-safe operations; internals prefixed with `__` are guarded by implementation locking rules.

## Risks
Callers must not forget `xchk_iscan_iter_finish` or teardown, because batched inode references can remain held. Marking an inode visited without holding an adequate inode lock can race live update predicates.

## Test/Build Signals
Build checks should cover all inline opstate helpers. Runtime tests should verify teardown releases batched inodes, trylock mode returns busy correctly, and live-update decisions change after finish/abort/visited transitions.
