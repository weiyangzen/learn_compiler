# Research: sources/linux/fs/configfs/symlink.c

## Purpose
This file implements configfs symlink creation and removal. Configfs symlinks are resolved at creation time to a target config item and act as references that can prevent target removal.

## Important APIs/Data Structures
- `configfs_symlink_mutex` serializes symlink attachment and protects interactions with rmdir detach preparation.
- `item_depth()`, `item_path_length()`, and `fill_item_path()` construct relative symlink bodies.
- `create_link()` increments the target dirent link count and creates a pinned link dirent.
- `configfs_symlink_inode_operations` uses `simple_get_link` and `configfs_setattr`.

## Control Flow
`configfs_symlink()` first checks that the parent directory is ready and supports `allow_link`. It temporarily unlocks the parent inode to resolve the target path with `kern_path()`, then relocks and revalidates the destination dentry. If allowed by the client callback, it creates the link under `configfs_symlink_mutex`. The symlink body is generated as a relative path from parent item to target item.

`configfs_unlink()` verifies the dentry is a configfs link, removes its dirent from the parent list, drops the dentry, calls the client `drop_link()` callback before decrementing the target's `s_links`, and releases both the link and target dirent references.

## Dependencies
It depends on VFS path lookup, configfs item operations, internal dirent creation from `dir.c`, inode creation from `inode.c`, and the shared symlink mutex used by rmdir.

## Integration Points
Directory inode operations expose `.symlink` and `.unlink` through `dir.c`. Client subsystems opt in by implementing `allow_link()` and optionally `drop_link()`.

## Risks
The code intentionally uses unusual locking to resolve symlink targets outside the parent inode lock, then revalidates after relocking. Missing revalidation would race with unlink or dentry replacement. Link counts block rmdir; incorrect increments/decrements can either leak busy state or allow removal while linked.

## Test/Build Signals
Tests should create links within configfs, reject links to non-configfs superblocks, exercise allow/drop callbacks, unlink links while target removal races, and verify relative symlink bodies resolve correctly at different depths.
