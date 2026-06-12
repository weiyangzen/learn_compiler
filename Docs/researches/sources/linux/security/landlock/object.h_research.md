# Research: sources/linux/security/landlock/object.h

## Purpose
Defines the Landlock object abstraction used to attach ephemeral policy references to underlying kernel objects safely.

## Important APIs and Data Structures
- `struct landlock_object_underops` contains a `release()` callback.
- `struct landlock_object` stores usage refcount, a spinlock, underlying object pointer, and either RCU/free or underops storage.
- `landlock_get_object()` increments usage when non-null.
- `landlock_create_object()` and `landlock_put_object()` are implemented in `object.c`.

## Control Flow
Ruleset code increments object refs when rules refer to inode objects. When refs drop to zero, object-specific release removes weak references from the underlying object and then RCU frees the wrapper.

## Dependencies
Depends on compiler annotations, refcounting, spinlocks, and RCU callback storage.

## Integration Points
Used by `fs.h/fs.c` for inode security blobs and by `ruleset.c` for rule keys of type `LANDLOCK_KEY_INODE`.

## Risks
The union means `underops` is not available after the object enters RCU-free state. The documented lock ordering with `inode->i_lock` nested inside object lock must be respected by filesystem users.

## Test/Build Signals
Build-time annotations document release locking. Runtime validation comes from inode teardown, ruleset free, and lockdep coverage.
