# Research: sources/linux/include/uapi/linux/fanotify.h

## Purpose
This header defines the fanotify userspace ABI for filesystem event notification and permission decisions.

## Important APIs/Data Structures
Event masks include file access, modify, open, move, create/delete, permission, pre-access, mount attach/detach, and rename events. Init and mark flags configure classes, reporting modes, pidfd/FID/name/mount reporting, and mark scope. Structures include `fanotify_event_metadata`, variable-length info records for FIDs, pidfds, errors, ranges, and mounts, plus `fanotify_response` and audit response info. Macros such as `FAN_EVENT_OK` and `FAN_EVENT_NEXT` iterate event buffers.

## Control Flow
The ABI flow is initialize fanotify fd, add or remove marks, read event records, parse optional info headers after metadata, and optionally write permission responses with allow/deny and audit information.

## Dependencies
It includes `linux/types.h` for UAPI scalar and filesystem ID types.

## Integration Points
It integrates with antivirus scanners, policy daemons, backup/indexing tools, container monitors, audit systems, and filesystem error reporters.

## Risks
Event records are variable length; incorrect iteration can overrun buffers or skip records. Some flags are not pure bitwise classes or mark types. Permission event handling can block filesystem operations, so daemons must respond correctly and handle queue overflow.

## Test/Build Signals
Build validation is header inclusion. Runtime tests should create marks for inode, mount, filesystem, and mount namespace scopes; parse FID/name records; exercise permission responses; and verify overflow and error-event handling.
