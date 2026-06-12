# Research: sources/linux/drivers/md/dm-cache-background-tracker.h

## Purpose
`dm-cache-background-tracker.h` declares the cache background-work tracker interface used between cache policies and the core dm-cache target. It documents that policies choose background migrations while the core target performs them later.

## Important APIs and Data Structures
`struct bt_work` embeds a list node, an rb-tree node, and a `struct policy_work`. The header forward-declares `struct background_tracker`, exports `btracker_work_cache`, and declares lifecycle, queueing, issuing, completion, demotion-count, and pending-promotion query functions. The key API detail is that `btracker_queue` copies the supplied work and may optionally return a pointer to the tracker's internal copy.

## Control Flow
The intended flow is create tracker with a maximum number of work entries, queue policy-selected work, issue queued work to the core target when requested, then complete the same internal `policy_work *` once migration/writeback finishes. Destroying allows queued work to remain but requires all issued work to be completed first.

## Dependencies
The header includes `<linux/vmalloc.h>` and `dm-cache-policy.h`, which brings in `struct policy_work` and dm cache block types. Implementations and users also rely on Linux list and rb-tree definitions available through included kernel headers.

## Integration Points
SMQ includes this header and stores a `struct background_tracker *` in `struct smq_policy`. The dm-cache target integrates indirectly by consuming `struct policy_work` objects from the policy vtable and returning them to the policy completion method.

## Risks
The header warns that the tracker has no locking, so callers must serialize access with a spinlock or equivalent. The requirement to pass the same internal `policy_work *` back on completion is important; completing a copied work item would corrupt memory because the implementation uses `container_of`.

## Test and Build Signals
Build signals include type compatibility with `dm-cache-policy.h` and the external slab cache symbol. Tests should assert the documented return values: `-EINVAL` for already queued work, `-ENOMEM` for capacity/allocation failure, and `-ENODATA` from issue when no work is available.
