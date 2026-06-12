# Research: sources/linux/fs/xfs/xfs_inode.h

## Purpose
`xfs_inode.h` defines the in-core XFS inode structure, inode state flags, locking flag model, inline helpers, and public inode operation prototypes. It is the central header for code that manipulates XFS inodes.

## Important APIs/Data Structures
- `struct xfs_inode` embeds mount/quota pointers, inode number/location, data/attr/COW forks, log item pointer, locks, pin count, health state, in-core flags, size/block/project/extent fields, unlinked-list pointers, embedded VFS inode, and ioend state.
- Inline helpers convert between VFS and XFS inodes, access forks, compute fork sizes, read inode size, compute new EOF, test/set/clear flags, classify internal/metadir/zoned/reflink/COW inodes, and choose data devices.
- In-core flags include reclaim, stale, new, flushing, pinned, EOF/COW block tags, inactive states, recovery, quota unchecked, and remapping.
- Lock flags model IOLOCK, MMAPLOCK, and ILOCK shared/exclusive modes plus lockdep subclass bits.
- Prototypes expose lookup, create/link/remove/rename, lock helpers, truncate/free, log force, unlinked reload, layout breaking, block accounting, and inode creation quota allocation.

## Control Flow
- Callers use inline classification and flag helpers before invoking heavier inode operations.
- Lock flags are passed to `xfs_ilock`/`xfs_iunlock` and multi-inode helpers implemented in `xfs_inode.c`.
- Inode lifecycle code moves through `XFS_INEW`, active state, inactive/reclaimable flags, and eventual reclaim/free.
- Fork helpers drive logging, bmap, attr, and data operations by selecting data/attr/COW forks safely.

## Dependencies
- Includes inode buffer, fork, and utility headers.
- Depends on XFS and Linux types for mounts, buffers, bmbt records, dquots, transactions, inodes, idmaps, and layout state.
- Relies on VFS inode fields for sizes, modes, mappings, i_rwsem, and generation.

## Integration Points
- Included by most XFS inode, directory, file, bmap, quota, logging, and repair-related code.
- `struct xfs_inode_log_item` from `xfs_inode_item.h` attaches logging state to each inode.
- `xfs_icache.c` and `xfs_inode.c` implement the declared lifecycle and operation functions.

## Risks
- `i_flags` and health fields require `i_flags_lock`; direct unlocked access is only safe in carefully documented contexts.
- Lock flag bit layout mixes mode bits and lockdep subclass bits; new flags must not collide.
- `XFS_ISIZE` returns VFS size for regular files but disk size for other inode types, which matters for truncation and blockgc.
- Internal/metadir inode classification changes with metadir feature state; callers must use helpers instead of hard-coded inode numbers.
- The union of `i_used_blocks`, `i_cowextsize`, and `i_flushiter` depends on inode/features and must be interpreted correctly.

## Test/Build Signals
- Header changes are high blast-radius and should compile across XFS, quota, realtime, reflink, DAX, and metadir configurations.
- Static assertions or lockdep failures often indicate lock flag/subclass misuse.
- Runtime tests should cover inode flag transitions, fork presence, internal inode classification, realtime/zoned allocation unit helpers, and remapping lock behavior.
