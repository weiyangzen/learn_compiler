# Research: sources/linux/fs/ocfs2/ioctl.c

## Purpose
Implements OCFS2 ioctl and file-attribute entry points, including space reservation, online group growth, reflink, aggregated filesystem info queries, FITRIM, and extent movement dispatch.

## Important APIs/data structures
- `ocfs2_fileattr_get()` and `ocfs2_fileattr_set()` expose VFS fileattr operations for OCFS2-visible inode flags.
- `ocfs2_ioctl()` dispatches OCFS2-specific ioctls and FITRIM.
- `ocfs2_compat_ioctl()` adapts compat pointer arguments for reflink and info requests.
- `ocfs2_info_handle()` processes an `ocfs2_info` request array whose elements are `struct ocfs2_info_request` derivatives.
- Info handlers fill block size, cluster size, max slots, label, UUID, feature flags, journal size, free inode counts, and free-fragmentation statistics.
- Free-space reporting uses `struct ocfs2_info_freeinode`, `struct ocfs2_info_freefrag`, chain lists, group descriptors, histograms, and coherent/non-coherent request flags.

## Control flow
Fileattr get takes a shared inode lock, refreshes inode flags, and returns visible flags. Fileattr set takes an exclusive inode lock, filters unsupported or unmodifiable bits, rechecks immutable/append capability under the cluster lock, starts a one-block transaction, updates `ip_attr`, ctime, and the dinode, then commits.

`OCFS2_IOC_INFO` copies the aggregate header from userspace, validates request count and pointer array, resolves each request pointer, checks magic/code/size, and calls a per-code handler. Simple handlers copy scalar superblock fields back. Free-inode scans iterate per-slot inode allocator system files. Free-fragmentation scans the global bitmap's chain list and group descriptors, updating chunk histograms and min/max/average free-run statistics. Coherent requests use system file inodes and cluster locks; non-coherent requests look up raw system-file blocks and read directly.

The main ioctl dispatcher handles reservation/unreservation through `ocfs2_change_file_space()`, group extension/addition under `CAP_SYS_RESOURCE` and mount write access, reflink argument copying, info handling, discard range trimming under `CAP_SYS_ADMIN`, and `OCFS2_IOC_MOVE_EXT` forwarding to `ocfs2_ioctl_move_extents()`.

## Dependencies
The file depends on Linux VFS ioctl, mount write, block-device discard, compat, capability, copy-to/from-user, and fileattr APIs. OCFS2 dependencies include allocation, DLM glue, file space changes, inode/journal updates, resize, refcount tree, sysfile lookup, directory lookup, buffer-head I/O, suballocator, and move-extents helpers.

## Integration points
OCFS2 file operations route user ioctls here. Resize tools use group add/extend commands, reflink tooling uses `OCFS2_IOC_REFLINK`, info tools query geometry and allocator state through `OCFS2_IOC_INFO`, fstrim uses `FITRIM`, and defrag tools use `OCFS2_IOC_MOVE_EXT`. Fileattr operations integrate with generic `FS_IOC_GETFLAGS`/`FS_IOC_SETFLAGS` style VFS handling.

## Risks
Userspace pointer arrays make `OCFS2_IOC_INFO` sensitive to compat handling, request-size validation, and partial error reporting. Non-coherent scans bypass normal group descriptor validation and must clamp bitmap sizes defensively. Coherent scans can take inode and cluster locks across many slots or groups, so latency can be high on large filesystems. Fileattr set must preserve unsupported bits and revalidate privileges while holding the OCFS2 inode lock. The source should be compiled because syntax or prototype drift in handler declarations would break this dispatch layer.

## Test/build signals
Build coverage requires OCFS2 ioctl constants and info structs, resize, reflink, trim, and move-extents support. Runtime tests should cover get/set flags, reservation ioctls, group add/extend permission failures and success paths, `OCFS2_IOC_INFO` with coherent and non-coherent requests, compat info/reflink calls, FITRIM on devices with and without discard, and extent-move ioctl propagation.
