# Research: sources/linux/fs/notify/inotify/inotify.h

## Purpose
`inotify.h` defines inotify's private event and mark structures plus conversion helpers used by the inotify userspace and fsnotify backend files.

## Important APIs/Data Structures
Key structures are `struct inotify_event_info`, which embeds `struct fsnotify_event` and carries mask, watch descriptor, rename cookie, and optional name, and `struct inotify_inode_mark`, which embeds `struct fsnotify_mark` and stores the inotify watch descriptor. Helpers include `INOTIFY_E()`, `inotify_mark_user_mask()`, watch accounting wrappers, `inotify_ignored_and_remove_idr()`, and `inotify_handle_inode_event()`.

## Control Flow
The header itself has no runtime flow, but it defines how events are cast from generic fsnotify events into inotify events and how kernel-internal mark flags are converted back to user-visible inotify mask bits.

## Dependencies
It depends on fsnotify backend definitions, inotify constants, slab cache declarations, and user accounting helpers when `CONFIG_INOTIFY_USER` is enabled.

## Integration Points
`inotify_user.c` allocates marks and exposes syscalls using these structures. `inotify_fsnotify.c` allocates event records and implements `inotify_fsnotify_ops`. `fdinfo.c` uses `inotify_mark_user_mask()` for proc output.

## Risks
The watch descriptor must stay synchronized between the mark and the group's IDR. Mask conversion must avoid exposing kernel-only bits while preserving user ABI bits such as `IN_ONESHOT` and `IN_EXCL_UNLINK`.

## Test/Build Signals
Build signals include successful compilation of both inotify objects and fdinfo combinations. Runtime signals include correct watch descriptor values in events and fdinfo, correct one-shot/exclude-unlink behavior, and watch accounting increments/decrements.
