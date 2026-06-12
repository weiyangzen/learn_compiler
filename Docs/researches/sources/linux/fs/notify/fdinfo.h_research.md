# Research: sources/linux/fs/notify/fdinfo.h

## Purpose
`fdinfo.h` declares proc fdinfo hooks for inotify and fanotify and provides null fallbacks when procfs is disabled.

## Important APIs/Data Structures
The exported declarations are `inotify_show_fdinfo(struct seq_file *, struct file *)` and `fanotify_show_fdinfo(struct seq_file *, struct file *)`, guarded by their feature configs. When `CONFIG_PROC_FS` is absent, both names are defined as `NULL` so file operations can compile without proc support.

## Control Flow
There is no runtime flow in this header. Its preprocessor branches select either real fdinfo callbacks or null placeholders for the file operation tables.

## Dependencies
The header depends on `linux/proc_fs.h` for procfs context and forward declarations of `struct seq_file` and `struct file`. It is consumed by inotify/fanotify userspace implementation files.

## Integration Points
`inotify_user.c` and `fanotify_user.c` include this header to set `.show_fdinfo` in their `file_operations`. `fdinfo.c` provides the real implementations when enabled.

## Risks
Incorrect config guards could produce missing symbols or non-null callbacks when procfs is unavailable. Because the header affects file operation initialization, fallback values must remain compatible with VFS expectations.

## Test/Build Signals
Build matrix coverage should include procfs enabled/disabled and inotify/fanotify enabled independently. A useful runtime signal is that `/proc/<pid>/fdinfo` contains watcher details only when procfs and the relevant watcher feature are enabled.
