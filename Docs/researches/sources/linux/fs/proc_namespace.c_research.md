# Research: sources/linux/fs/proc_namespace.c

## Purpose
`proc_namespace.c` implements `/proc/<pid>/mounts`, `/proc/<pid>/mountinfo`, and `/proc/<pid>/mountstats`. It formats a target task's mount namespace relative to that task's root and exposes poll notifications for mount table changes.

## Important APIs/Data Structures
The external file-operation objects are `proc_mounts_operations`, `proc_mountinfo_operations`, and `proc_mountstats_operations`. Internal helpers include `show_vfsmnt()`, `show_mountinfo()`, `show_vfsstat()`, `show_sb_opts()`, `show_vfsmnt_opts()`, `mangle()`, and `mounts_open_common()`. `struct proc_fs_opts` maps flag bits to option strings, and the seq private state is `struct proc_mounts`.

## Control Flow
Open operations call `mounts_open_common()`, which resolves the proc target task, pins its mount namespace, snapshots its filesystem root, opens a private seq file using `mounts_op`, and installs the chosen formatter. Seq iteration then calls the formatter for each `vfsmount`. `show_vfsmnt()` emits legacy mount table lines, `show_mountinfo()` emits IDs, roots, propagation tags, and filesystem data, and `show_vfsstat()` emits mountstats text plus filesystem-specific stats. Release drops the saved root path and namespace. `mounts_poll()` watches the namespace poll waitqueue and reports priority/error events when `ns->event` changes.

## Dependencies
The file depends on mount namespace types, task namespace lookup, security option display hooks, seq/path escaping helpers, mount propagation helpers from `pnode.h`, and proc internals for `get_proc_task()`.

## Integration Points
This code is a procfs face over namespace state managed elsewhere. It calls superblock methods such as `show_devname`, `show_options`, and `show_stats`, uses `security_sb_show_options()`, and respects chroot-relative path rendering through `seq_path_root()`.

## Risks
Output correctness depends on escaping spaces, tabs, newlines, backslashes, and `#`. The open path must handle racing task exit, missing `nsproxy`, and missing `fs`. Mounts outside the proc task's root can return `SEQ_SKIP`, and poll correctness depends on comparing `m->poll_event` against `ns->event`.

## Test/Build Signals
Build signals are the exported proc file operation objects resolving with namespace and seq helpers. Runtime signals include stable output from `/proc/self/mounts`, `/proc/self/mountinfo`, `/proc/self/mountstats`, correct idmapped/shared/slave tags, and poll wakeups after mount namespace changes.
