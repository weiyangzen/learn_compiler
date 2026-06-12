# Research: sources/linux/fs/notify/inotify/inotify_user.c

## Purpose
`inotify_user.c` implements userspace inotify syscalls, fd operations, sysctl limits, watch descriptor IDR management, watch creation/update/removal, and event copying to userspace.

## Important APIs/Data Structures
Major entry points are `inotify_init`, `inotify_init1`, `inotify_add_watch`, `inotify_rm_watch`, `inotify_read`, `inotify_poll`, `inotify_ioctl`, and `inotify_release`. Important data includes `inotify_inode_mark_cachep`, `group->inotify_data.idr`, `idr_lock`, `ucounts`, `overflow_event`, and max queued event/watch/instance sysctl values.

## Control Flow
`do_inotify_init()` validates fd flags, allocates a group, creates an overflow event, initializes IDR/accounting, and returns an anon inode fd. `inotify_add_watch()` validates masks and fd type, resolves the path, checks read permission and LSM policy, then updates an existing mark or allocates a new mark and watch descriptor. `inotify_read()` dequeues events under `notification_lock`, copies fixed and optional name data to userspace, and destroys events. `inotify_rm_watch()` finds the mark by wd and destroys it.

## Dependencies
The file depends on fsnotify group/mark/queue APIs, anon inode fd creation, IDR, ucounts, sysctl, path lookup and permissions, LSM `security_path_notify()`, memcg accounting, poll/wait/fasync support, and checkpoint-restore ioctl support when enabled.

## Integration Points
It consumes `inotify_fsnotify_ops` from `inotify_fsnotify.c`, reports fdinfo through `inotify_show_fdinfo()`, uses mark functions from `mark.c`, and exposes standard Linux inotify syscalls to userspace.

## Risks
IDR reference accounting is delicate: each wd entry owns a mark reference and find/remove paths take temporary references. Mask update semantics must preserve ABI behavior for `IN_MASK_ADD`, `IN_MASK_CREATE`, `IN_DONT_FOLLOW`, `IN_ONLYDIR`, `IN_EXCL_UNLINK`, and `IN_ONESHOT`. Event read sizing must match the padded `struct inotify_event` wire format.

## Test/Build Signals
Build checks verify inotify constants match fsnotify bits and that `ALL_INOTIFY_BITS` has the expected weight. Runtime tests should cover init flags, add/update/create watch masks, recursive child events on directories, rm watch, close cleanup, fdinfo, FIONREAD, nonblocking reads, poll readiness, queue overflow, and sysctl limits.
