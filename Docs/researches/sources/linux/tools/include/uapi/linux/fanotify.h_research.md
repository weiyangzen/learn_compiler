# Research: sources/linux/tools/include/uapi/linux/fanotify.h

## Purpose

`fanotify.h` defines the fanotify userspace ABI for filesystem event monitoring and permission decisions. It provides event masks, initialization flags, mark flags, event record layouts, response records, and helpers for walking event buffers.

## Important APIs and Data Structures

Key structures are `struct fanotify_event_metadata`, `fanotify_event_info_header`, `fanotify_event_info_fid`, `fanotify_event_info_pidfd`, `fanotify_event_info_error`, `fanotify_event_info_range`, `fanotify_event_info_mnt`, `fanotify_response`, and response-info variants. Important macros include `FAN_ACCESS`, `FAN_MODIFY`, `FAN_OPEN_PERM`, `FAN_REPORT_*`, `FAN_MARK_*`, `FAN_ALLOW`, `FAN_DENY`, `FAN_DENY_ERRNO()`, `FAN_EVENT_OK()`, and `FAN_EVENT_NEXT()`.

## Control Flow

Userspace initializes a fanotify group, adds marks, reads variable-length event records, validates each record with `FAN_EVENT_OK`, follows optional info records, and replies to permission events with `fanotify_response` plus optional audit information.

## Dependencies

The file includes `<linux/types.h>` for integer and `__kernel_fsid_t` types. It references file handles and pidfds through opaque payloads and integer descriptors.

## Integration Points

It integrates VFS event generation, filesystem ID reporting, permission mediation, audit reporting, mount events, and file-handle based reopen flows such as `open_by_handle_at`.

## Risks

Many flags are not pure bitwise categories, especially class and mark-type fields. Event records are variable length, so buffer iteration must validate lengths. Permission response errno encoding uses upper bits and should preserve `FAN_DENY`.

## Test and Build Signals

Signals include compiling fanotify consumers, reading mixed metadata/info records, permission allow/deny tests, overflow/error event handling, and report-mode combinations for FID, names, pidfds, ranges, and mount IDs.
