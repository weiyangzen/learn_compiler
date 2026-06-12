# Research: sources/linux/fs/notify/fanotify/fanotify.h

## Purpose
`fanotify.h` defines fanotify's internal event, mark, file-handle, and helper abstractions. It is the shared private interface between the fanotify fsnotify backend and the userspace-facing fanotify implementation.

## Important APIs/Data Structures
Key structures are `struct fanotify_fh`, `struct fanotify_info`, `struct fanotify_event`, `struct fanotify_fid_event`, `struct fanotify_name_event`, `struct fanotify_error_event`, `struct fanotify_path_event`, `struct fanotify_mnt_event`, `struct fanotify_perm_event`, and `struct fanotify_mark`. Inline accessors such as `fanotify_event_object_fh()`, `fanotify_event_info()`, `fanotify_event_path()`, `FANOTIFY_FE()`, `FANOTIFY_NE()`, `FANOTIFY_EE()`, `FANOTIFY_PE()`, `FANOTIFY_ME()`, and `FANOTIFY_PERM()` provide typed views over the base event. Helper predicates classify permission, error, mount, hashed, and range-carrying events.

## Control Flow
The header establishes how fanotify code allocates a concrete event, initializes the embedded `struct fsnotify_event`, tags it with an `enum fanotify_event_type`, and later casts it back based on that type. Name/fid helpers impose a strict buffer layout order: directory file handle, optional second directory file handle, optional file handle, first name, then second name.

## Dependencies
It depends on `linux/fsnotify_backend.h`, path and slab APIs, exportfs file-handle support, hash table primitives, and kernel string helpers. It assumes fsnotify groups, marks, events, and user-visible fanotify constants are defined by common headers.

## Integration Points
`fanotify_user.c` uses these types when formatting records for userspace, maintaining permission events, and tracking marks. The fanotify fsnotify backend uses the same helpers to allocate, merge, and free events. `fdinfo.c` uses `struct fanotify_mark` and `fanotify_mark_user_flags()` for proc fdinfo output.

## Risks
The variable-length `struct fanotify_info` layout is order-sensitive; adding fields or copying names/file handles out of order can corrupt userspace records. File-handle inline versus external buffer handling has alignment and lifetime constraints. Permission events embed response state that must stay synchronized with queue and access-list transitions.

## Test/Build Signals
Build-time `BUILD_BUG_ON()` checks validate file-handle and event-type bit layouts. Relevant runtime coverage includes fanotify init/mark/read/write tests, fid/name reporting, rename reporting, permission responses, filesystem error events, mount namespace events, and `/proc/<pid>/fdinfo` fanotify output.
