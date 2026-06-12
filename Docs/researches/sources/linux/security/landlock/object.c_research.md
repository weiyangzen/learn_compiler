# Research: sources/linux/security/landlock/object.c

## Purpose
Implements reference-counted Landlock wrapper objects that tie ruleset entries to underlying kernel objects such as inodes.

## Important APIs and Data Structures
- `landlock_create_object()` allocates and initializes a `struct landlock_object`.
- `landlock_put_object()` decrements usage, invokes underlying release operations when the last reference drops, and frees the object through RCU.
- `struct landlock_object_underops` supplies the object-type-specific release callback.

## Control Flow
Creation validates release operations and underlying object pointer, sets usage to one, initializes the spinlock, stores underops, and records the underlying object. Put either decrements a non-final ref or, on final ref, takes the object lock, calls `underops->release()` with the lock held for object-type cleanup, and schedules `kfree_rcu()`.

## Dependencies
Depends on refcount, spinlock, RCU free, slab allocation, and release callbacks supplied by object users.

## Integration Points
`fs.c` creates inode-backed objects and supplies `release_inode()`. `ruleset.c` holds and drops object refs as inode rules are inserted and freed.

## Risks
The release callback is responsible for unlocking `object->lock`, making the locking contract unusual and important. `landlock_put_object()` may sleep because the release callback can call `iput()`.

## Test/Build Signals
Functional signals include no leaks after ruleset free, safe inode object cleanup under concurrent rule addition, and no RCU use-after-free reports.
