# Research: sources/linux/drivers/infiniband/sw/rdmavt/srq.c

## Purpose
`srq.c` implements RDMAVT shared receive queue verbs. It creates, resizes, queries, and destroys SRQs, including user-mappable receive queues and SRQ limit event state.

## Important APIs/Data Structures
The public APIs are `rvt_driver_srq_init`, `rvt_create_srq`, `rvt_modify_srq`, `rvt_query_srq`, and `rvt_destroy_srq`. Important structures include `struct rvt_srq`, `struct rvt_rq`, `struct rvt_krwq`, `struct rvt_rwq`, `struct rvt_rwqe`, and mmap tracking through `struct rvt_mmap_info`.

## Control Flow
Initialization sets the device SRQ allocation counter and lock. Creation validates basic SRQ type and max WR/SGE limits, allocates a circular receive queue through `rvt_alloc_rq`, optionally creates mmap metadata and returns an offset to userspace, initializes locks and limit, then increments the device SRQ allocation count. Modification either resizes the queue or updates the limit. Resize allocates a replacement queue, optionally prepares a user mmap offset response, locks the old queue, validates head/tail, copies pending WQEs into the new layout, swaps pointers, updates mmap info, and frees the old queue. Query returns current max WR, max SGE, and limit. Destruction decrements the allocation count, releases mmap info, and frees the queue.

## Dependencies
The file depends on Linux vmalloc/slab helpers, RDMA uverbs ioctl data paths, `qp.h` for `rvt_alloc_rq`, `vt.h` for device helpers, and RDMAVT mmap helpers such as `rvt_create_mmap_info`, `rvt_update_mmap_info`, and `rvt_release_mmap_info`.

## Integration Points
`vt.c` installs these functions into `ib_device_ops`. `qp.c` consumes SRQ entries in `rvt_get_rwqe` and posts entries through `rvt_post_srq_recv`. User mmap integration shares the RDMAVT pending mmap list with QP/CQ code.

## Risks
Resizing is the riskiest path: user-writable head/tail values must be validated, existing WQEs must fit in the new queue, and mmap metadata must be updated without exposing stale memory. Limit events depend on `srq->limit` and queue counts being synchronized with the receive consumer path. Allocation counters must remain balanced on all error exits.

## Test/Build Signals
Signals include SRQ create/modify/query/destroy verbs, resize with pending entries, user mmap SRQ creation/resizing, posting SRQ receives, receive consumption crossing `srq_limit`, and fault injection on mmap offset copy or allocation failures.
