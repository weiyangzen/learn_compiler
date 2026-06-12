# Research: sources/linux/fs/notify/fanotify/fanotify_user.c

## Purpose
`fanotify_user.c` implements the userspace fanotify ABI: `fanotify_init`, `fanotify_mark`, read/poll/write/ioctl/release file operations, sysctl limits, permission-event response handling, fd/fid/pidfd/range/mount record formatting, and fanotify mark lifecycle management.

## Important APIs/Data Structures
The file defines `fanotify_fops`, `SYSCALL_DEFINE2(fanotify_init)`, `do_fanotify_mark()`, fanotify mark add/remove helpers, event copy helpers, permission response parsing, and sysctl-backed limits. Important data includes `group->fanotify_data`, per-user `ucounts`, `perm_group_list`, permission `access_list`, merge hashes, overflow events, `struct fan_fsid`, and slab caches for fanotify marks/events.

## Control Flow
`fanotify_init` validates privilege, class, fid/mount/pidfd flags, queue limits, and event fd flags, then allocates an fsnotify group and anon inode fd. `fanotify_mark` resolves a path or fd, validates mark type and mask compatibility, checks permissions/security hooks, validates fid support when needed, then adds/removes/flushed fsnotify marks. `fanotify_read` dequeues one or more events, formats metadata and info records, installs event fds/pidfds, and either frees notification events or moves permission events to `access_list`. `fanotify_write` receives `struct fanotify_response`, validates allow/deny/audit/error info, completes matching permission events, and wakes waiters.

## Dependencies
It uses fsnotify group/mark/queue APIs, anon inode file creation, VFS path lookup/opening, pidfd helpers, memcg accounting, ucounts, security hooks, exportfs file-handle support, sysctl registration, mount namespace helpers, and capability checks. `CONFIG_FANOTIFY_ACCESS_PERMISSIONS`, `CONFIG_SYSCTL`, `CONFIG_AUDITSYSCALL`, split-arg64, and compat configuration alter available paths.

## Integration Points
The file is the primary bridge from userspace syscalls to core fsnotify. It plugs `fanotify_show_fdinfo()` into the fd operations, calls `fsnotify_add_mark_locked()`, `fsnotify_find_mark()`, `fsnotify_recalc_mask()`, and `fsnotify_clear_marks_by_group()`, and uses fanotify event objects created by the backend. Permission event behavior also integrates with `fsnotify_open_perm_and_set_mode()` in `fsnotify.c`.

## Risks
ABI validation is dense and flag combinations are easy to regress, especially around fid/name/target fid, mount namespace reporting, pre-content events, unprivileged groups, and ignored mask semantics. Permission events can deadlock or leak waits if state transitions, fd installation, or release cleanup are mishandled. File-handle and pidfd copy paths must keep event length calculations synchronized with actual userspace copies.

## Test/Build Signals
Build signals include fanotify slab cache setup in `device_initcall`, `BUILD_BUG_ON()` flag-count checks, and config-gated permission support. Test signals should cover syscall argument validation, mark add/remove/flush for inode/mount/sb/mntns, fdinfo output, queue overflow, event merging, fid/name/rename records, permission allow/deny/timeouts, unprivileged mode restrictions, and mount event reporting.
