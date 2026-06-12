# Research: sources/linux/include/linux/dcache.h

## Purpose
`dcache.h` declares the VFS directory-entry cache data structures and helper APIs. It defines how names, dentries, dentry operations, flags, references, aliases, lookup state, and path rendering are represented to filesystems and VFS code.

## Important APIs/data structures
`struct qstr` stores a name pointer plus packed length/hash metadata. `struct dentry` is the central cached directory entry object with RCU lookup fields, parent/name/inode pointers, short inline name storage, operation pointer, superblock, lockref, LRU/wait state, child and alias lists, and unioned lifecycle linkage. `struct dentry_operations` provides filesystem callbacks for revalidation, hashing, comparison, deletion, release, pruning, automount, manage, and real-dentry resolution.

The flag enum defines operation capability bits, disconnected state, mount/autofs management, LRU state, entry type bits, encryption no-key names, parallel lookup, RCU freeing behavior, and persistence. APIs cover allocation, instantiation, hashing, lookup, alias management, pruning/shrinking, path formatting, reference management, mount checks, type tests, inode access, real dentry/inode resolution, name snapshots, and child/sibling iteration.

## Control flow
Filesystems allocate dentries, attach inodes with `d_instantiate()` or create negative dentries, hash them with `d_rehash()`, and drop references through `dput()`. Path lookup consults hashes, entry type bits, revalidation callbacks, and parallel lookup state. Shrinkers prune unused dentries, while rename/move helpers update tree relationships under locking and `rename_lock`.

## Dependencies
The header depends on atomic operations, hlist/list APIs, RCU, lockref, spinlocks, seqlocks, wait queues, string hashing, cache alignment, and inode/superblock/path types. Endianness controls the packed hash/length layout.

## Integration points
It is a core VFS contract consumed by filesystems, mount/path lookup code, overlay/union filesystems through `d_real()`, fsnotify/mount management through flags, and memory pressure shrinkers. Dentry operation callbacks must match locking rules documented outside the header.

## Risks
Many fields are RCU or lock protected; direct mutation outside VFS rules risks races. Entry type flags and `d_inode` state can differ for overlay/whiteout/fallthrough cases, so callers must choose between `d_is_*()` and `d_really_is_*()` helpers carefully. Reference helpers must not be used on zero-ref dentries, and `dget()` under descendant locks can deadlock.

## Test/build signals
Build signal is broad VFS/filesystem compilation. Runtime signals include path lookup, negative dentry behavior, automount/mountpoint handling, alias iteration, rename/move operations, dcache shrinking, and overlay/real-inode helpers passing filesystem tests.
