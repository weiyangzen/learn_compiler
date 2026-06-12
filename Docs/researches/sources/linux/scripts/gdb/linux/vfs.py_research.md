# Research: sources/linux/scripts/gdb/linux/vfs.py

## Purpose
`vfs.py` provides small GDB helpers for VFS path reconstruction and inode-to-dentry lookup.

## Important APIs/Data Structures
The main helper is `dentry_name(d)`, which recursively walks `d_parent` and appends `d_name.name`. It registers `$lx_dentry_name(PTR)` and `$lx_i_dentry(PTR)`. The file caches `struct dentry` for `container_of()` conversion from inode dentry hash/list nodes.

## Control Flow
`dentry_name()` stops at the root/self parent or null parent, then recursively builds a slash-separated path. `DentryName.invoke()` returns that path. `InodeDentry.invoke()` checks `inode_ptr["i_dentry"]["first"]` and either returns an empty string or converts the embedded `d_u` node back to `struct dentry *`.

## Dependencies
The module depends on GDB Python and `linux.utils`. It assumes current `struct dentry` and inode `i_dentry` layout.

## Integration Points
`proc.py` uses `dentry_name()` to reconstruct mount paths for `lx-mounts`. The registered functions support direct debugger expressions.

## Risks
Recursive parent walking has no explicit cycle guard beyond root/self-parent detection. Deleted, anonymous, or corrupted dentries can produce incomplete or misleading paths. `$lx_i_dentry` returns an empty string when no dentry exists, not a null pointer.

## Test/Build Signals
Validate with dentries from known mounted filesystems and compare reconstructed paths with expected mount points. Test inodes with and without associated dentries.
