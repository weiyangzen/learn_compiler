# Research: sources/linux/drivers/s390/scsi/zfcp_reqlist.h

## Purpose
Provides the zfcp driver's in-memory tracker for pending FSF requests, keyed by request id, so completions, aborts, and recovery paths can find and remove outstanding `struct zfcp_fsf_req` objects.

## Important APIs/Data Structures
`struct zfcp_reqlist` contains a spinlock and 128 hash buckets of `struct list_head`. Public inline helpers are `zfcp_reqlist_alloc`, `zfcp_reqlist_free`, `zfcp_reqlist_find`, `zfcp_reqlist_find_rm`, `zfcp_reqlist_add`, `zfcp_reqlist_move`, and `zfcp_reqlist_apply_for_all`. `_zfcp_reqlist_find` is the unlocked bucket lookup helper, and `zfcp_reqlist_hash` maps `u64 req_id` to a bucket.

## Control Flow
Allocation zeroes the container, initializes the lock and every bucket. Adds hash the request id and append to the bucket tail. Lookup and lookup-remove take `rl->lock`, search the bucket, optionally delete the list node, and return the request pointer. Move splices every bucket into a caller-provided list. Apply iterates every bucket while holding the reqlist lock and calls a caller callback without using a safe iterator.

## Dependencies
Depends on Linux list, spinlock, allocation, and type primitives plus the surrounding zfcp definition of `struct zfcp_fsf_req` with `req_id` and `list` members.

## Integration Points
The adapter request list is used by zfcp FSF submission/completion and by SCSI error handling to match a `host_scribble` request id back to a pending FSF command. `zfcp_scsi.c` uses `zfcp_reqlist_find` for aborts and `zfcp_reqlist_apply_for_all` to null out SCSI command pointers after successful task management.

## Risks
`zfcp_reqlist_free` deliberately `BUG_ON`s if the list is not empty, so teardown must drain requests first. `zfcp_reqlist_apply_for_all` forbids callback-side list mutation and holds the spinlock for the full traversal, so callbacks must be short and non-sleeping. Returned request pointers are not refcounted by this helper, so callers need their own lifetime serialization.

## Test/Build Signals
Compile coverage comes from zfcp users including this header. Runtime signals include no duplicate/stale request ids, successful abort lookup/removal, clean adapter teardown without the `BUG_ON`, and lockdep staying quiet around callback use.
