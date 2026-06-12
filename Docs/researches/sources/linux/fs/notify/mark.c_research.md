# Research: sources/linux/fs/notify/mark.c

## Purpose
`mark.c` implements fsnotify mark and connector lifetime management. It attaches marks to watched objects, keeps aggregate object masks up to date, manages inode references and superblock watcher counters, destroys marks safely under SRCU, and clears marks by object or group.

## Important APIs/Data Structures
Important public functions include `fsnotify_init_mark()`, `fsnotify_add_mark_locked()`, `fsnotify_add_mark()`, `fsnotify_find_mark()`, `fsnotify_put_mark()`, `fsnotify_destroy_mark()`, `fsnotify_clear_marks_by_group()`, `fsnotify_destroy_marks()`, `fsnotify_recalc_mask()`, `fsnotify_prepare_user_wait()`, `fsnotify_finish_user_wait()`, `fsnotify_unmount_inodes()`, and `fsnotify_init_connector_caches()`. Key structures are `struct fsnotify_mark`, `struct fsnotify_mark_connector`, `struct fsnotify_inode_mark_connector`, and `struct fsnotify_sb_info`.

## Control Flow
Adding a mark takes `group->mark_mutex`, initializes alive/attached flags, links it into the group list, attaches or creates an object connector, orders the object list by group priority, then recalculates masks. Removing a mark detaches it from the group list, drops object-list references, recalculates masks and inode references, possibly detaches/free-connectors, and queues final mark free after an SRCU grace period. Object teardown walks connector mark lists and destroys each mark while handling races with group cleanup.

## Dependencies
The file depends on fsnotify backend definitions, inode/mount/superblock/mount-namespace connector fields, SRCU, workqueues, refcounting, slab caches, spinlocks/mutexes, and VFS inode/superblock lifetime primitives.

## Integration Points
All front ends use this file to add, find, update, and destroy marks. `fsnotify.c` reads aggregate masks and iterates object mark lists under `fsnotify_mark_srcu`. Superblock unmount code uses `fsnotify_unmount_inodes()`, and group destruction relies on `fsnotify_clear_marks_by_group()` and deferred mark cleanup.

## Risks
Lock ordering is strict: `group->mark_mutex`, then `mark->lock`, then `connector->lock`. Violations can deadlock. Connector detachment must not drop inode references under spinlock. SRCU and refcount interactions protect concurrent dispatch, so premature freeing or missing wakeups can cause use-after-free or group destruction hangs. Aggregate mask recalculation affects event filtering for all backends.

## Test/Build Signals
Runtime tests should stress concurrent add/remove, group close during event delivery, unmount with watched inodes, evictable fanotify marks, parent-child dentry flag updates, duplicate mark rejection, and mount/sb/mntns mark cleanup. Build signals include successful cache initialization during fsnotify core init and exported symbol resolution for backend modules.
