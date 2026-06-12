# Research: sources/linux/fs/notify/fanotify/fanotify.c

## Purpose
This file implements fanotify's internal fsnotify event handling: matching marks, allocating event objects, merging queued events, waiting for permission responses, encoding file handles, and freeing fanotify-specific state.

## Important APIs/Data Structures
Key event types are path, path permission, FID, FID+name, filesystem error, mount, and overflow events represented by `struct fanotify_event` wrappers from `fanotify.h`. Major functions include equality/hash helpers, `fanotify_merge`, `fanotify_get_response`, `fanotify_group_event_mask`, `fanotify_encode_fh_len`, `fanotify_encode_fh`, event allocators, `fanotify_alloc_event`, `fanotify_get_fsid`, `fanotify_insert_event`, `fanotify_handle_event`, and event/free callbacks. The exported `fanotify_fsnotify_ops` connects the file to the fsnotify core.

## Control Flow
Fsnotify calls `fanotify_handle_event`. The function verifies bit compatibility with `BUILD_BUG_ON`, filters the raw mask through `fanotify_group_event_mask`, prepares user waits for permission events, obtains fsid data for FID-reporting groups, allocates the right event shape, and inserts it into the group queue. Non-permission events may merge through a hash bucket capped by `FANOTIFY_MAX_MERGE_EVENTS`; permission events wait in `fanotify_get_response` until user space allows, denies, cancels, or a signal interrupts the wait. Allocation chooses path, permission, FID, name, error, or mount event based on group flags, event mask, available path, mount id, and dir/name data. Free paths release pid refs, paths, external file-handle buffers, mempool entries, or kmem-cache objects according to event type.

## Dependencies
The file depends on fsnotify backend APIs, fanotify internal definitions, exportfs file-handle encoding, path and mount APIs, pid/user namespace references, audit for permission responses, memcg charging, mempools for error events, wait queues, hashing helpers, and the caches initialized by fanotify user setup.

## Integration Points
`fanotify_fsnotify_ops` is used when fanotify groups are allocated in user-facing fanotify setup. `fanotify_user.c` later reads queued events, writes permission responses, manages marks, initializes caches, and owns group private data. The fsnotify iterator supplies marks and object data; exportfs supplies stable file handles for FID reporting.

## Risks
Event filtering must respect group flags or user space receives unusable events. Merge logic must not merge permission events and must preserve directory-vs-file and rename semantics. File-handle encoding can fail or allocate external buffers, so cleanup paths must remain exact. Permission waits have cancellation races between signal delivery, user response, and event queue removal. Memory allocation policy differs for unlimited and limited queues, affecting OOM behavior and event loss. FID/name allocation for rename events depends on `match_mask` and can silently omit old or new names if matching logic is wrong.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_FANOTIFY`, `EXPORTFS`, and matching fanotify header definitions. Runtime tests should cover path events, FID events, name events, rename old/new reporting, mount events, filesystem error merging, permission allow/deny/custom errno responses, interrupted permission waits, event queue overflow, merge behavior under repeated events, and cleanup of path refs, pid refs, external file-handle buffers, and mempool-backed error events.
