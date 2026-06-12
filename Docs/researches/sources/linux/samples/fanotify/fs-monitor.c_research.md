# Research: sources/linux/samples/fanotify/fs-monitor.c

## Purpose

Userspace fanotify sample that monitors filesystem-level error notifications and decodes error and file-handle records.

## Important APIs and Data Structures

Uses `fanotify_init(FAN_CLASS_NOTIF | FAN_REPORT_FID)`, `fanotify_mark(... FAN_MARK_FILESYSTEM, FAN_FS_ERROR ...)`, fanotify metadata iteration macros, `fanotify_event_info_error`, `fanotify_event_info_fid`, and file-handle decoding.

## Control Flow

Main requires a path, creates a fanotify fd, marks the filesystem for `FAN_FS_ERROR`, then reads events forever. Each event is checked for `FAN_FS_ERROR` and `FAN_NOFD`, then all variable-length info records are walked and printed.

## Dependencies

Depends on fanotify userspace headers, filesystem support for error reporting, libc read/open/error helpers, and compatibility fallback definitions for older headers.

## Integration Points

Built as `fs-monitor` by the sample Makefile and run against a filesystem path to observe kernel FAN_FS_ERROR events.

## Risks

The monitor loops forever and exits on read errors; fallback constants must match kernel ABI; file-handle decoding only recognizes `FILEID_INO32_GEN` and invalid superblock-error handles.

## Test and Build Signals

Build signal is userspace compilation with `-Wall`. Runtime signals are successful mark setup, printed records when the filesystem emits errors, and clear failures from `fanotify_init`, `fanotify_mark`, or `read`.
