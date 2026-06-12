# Research: sources/linux/include/linux/path.h

## Purpose
Defines the VFS `struct path` pair of mount and dentry plus helper declarations for reference management and equality checks.

## Important APIs/Data Structures
`struct path` contains `struct vfsmount *mnt` and `struct dentry *dentry`, marked `__randomize_layout`. APIs are `path_get()`, `path_put()`, inline `path_equal()`, and `__free_path_put` for cleanup attribute use.

## Control Flow
`path_equal()` compares both mount and dentry pointer identity. `path_get()` and `path_put()` are declared for incrementing and dropping references. The cleanup macro lets scoped variables call `path_put()` automatically.

## Dependencies
Forward declares `struct dentry` and `struct vfsmount`; relies on cleanup macro conventions in includers.

## Integration Points
VFS, file, namespace, and pathname resolution code pass `struct path` objects to represent a resolved object in a mount namespace.

## Risks
Pointer equality is not path string equality; callers must use it only for identical object checks. Cleanup use requires initialized paths so `path_put()` sees a valid empty or referenced path.

## Test/Build Signals
Build signals include VFS users and cleanup-attribute users. Runtime validation centers on reference count balance and correct mount+dentry comparisons.
