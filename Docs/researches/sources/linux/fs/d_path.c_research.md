# Research: sources/linux/fs/d_path.c

## Purpose
This file implements kernel pathname rendering helpers and the `getcwd` syscall. It walks dentry and mount parent chains backward into caller-provided buffers, handles deleted and unreachable paths, supports synthetic dentry names, and retries safely across concurrent rename and mount changes.

## Important APIs/Data Structures
- `struct prepend_buffer` tracks a reverse-growing output buffer.
- `prepend_char()`, `prepend_copy()`, `prepend()`, and `prepend_name()` build path strings from the end of the buffer while tolerating races.
- `prepend_path()` and `__prepend_path()` walk dentries and mounts up to a supplied root and classify absolute, detached, escaped, or rooted paths.
- `__d_path()`, `d_absolute_path()`, `d_path()`, `dynamic_dname()`, `simple_dname()`, `dentry_path_raw()`, and `dentry_path()` are exported or internal pathname helpers.
- `SYSCALL_DEFINE2(getcwd)` implements the user-visible current-working-directory syscall.

## Control Flow
Path rendering writes a trailing NUL, then prepends names and slashes while moving from a dentry toward the root. `prepend_path()` first attempts the walk under RCU with sequence checks on `rename_lock` and `mount_lock`. If a concurrent rename or mount update is detected, it retries using the sequence-lock slow path. If a copied name pointer and length mismatch during a race, `prepend_copy()` fills placeholder bytes and the later sequence retry discards the result.

`d_path()` handles synthetic dentries through `d_op->d_dname()` unless the dentry is a mounted root, gets the current fs root under the fs_struct seqcount, appends `" (deleted)"` for unlinked dentries, and renders relative to the process root. `__d_path()` renders relative to an explicit root and returns NULL if unreachable. `d_absolute_path()` renders from the global root and rejects detached paths. `getcwd` renders current `pwd` relative to current root, prefixes `(unreachable)` if needed, and copies the result to userspace with length/error semantics.

## Dependencies
The file depends on VFS dentries, mounts, mount namespaces, fs_struct roots, RCU, seqcount/seqlock retry helpers, `copy_from_kernel_nofault()`, usercopy, name allocation helpers, and dentry operations. It includes `mount.h` and `internal.h` for mount internals.

## Integration Points
Kernel subsystems use `d_path()` and related helpers for procfs fd links, diagnostics, audit-style path rendering, synthetic filesystem names, and raw dentry paths. Filesystems with dynamic dentries integrate by providing `d_dname()` and commonly using `dynamic_dname()` or `simple_dname()`. Userspace reaches this code through `getcwd`.

## Risks
Path rendering is inherently racy with rename, unmount, and namespace changes. The reverse buffer must mark overflow by setting `len` negative and callers must use the returned pointer rather than the original buffer start. Deleted path suffixes are ambiguous by design. Detached or escaped paths must be classified carefully because callers distinguish NULL, `-EINVAL`, and `(unreachable)` behavior.

## Test/Build Signals
Runtime tests should cover normal absolute and relative paths, long path overflow, deleted cwd returning `-ENOENT`, deleted dentries showing deletion markers, chroot/pivot-root unreachable cwd, dynamic dentry names, concurrent rename/mount stress, detached paths, and userspace `getcwd` buffer size errors. Build signals include exported `d_path` and `dentry_path_raw` symbols.
