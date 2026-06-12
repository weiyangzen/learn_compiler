# Research: sources/linux/include/linux/ceph/osd_client.h

## Purpose
Declares the in-kernel OSD client: request objects, operation payloads, sparse reads, watch/notify linger requests, OSD connection tracking, map handling, and high-level RADOS object call helpers.

## Important APIs/Data Structures
- `struct ceph_sparse_read` and `ceph_sparse_extent` model sparse-read reply parsing.
- `struct ceph_osd` represents one OSD connection plus request, linger, and backoff trees.
- `struct ceph_osd_data` and `ceph_osd_req_op` describe per-op payloads and op-specific arguments.
- `struct ceph_osd_request_target` caches object-to-PG/OSD mapping results.
- `struct ceph_osd_request` is the in-flight request object with flexible op array.
- `struct ceph_osd_linger_request` represents watch/notify registrations.
- APIs allocate/init ops, attach pages/bvecs/bios/iters, start/wait/cancel requests, handle maps, and perform watch/notify/list-watchers.

## Control Flow
Callers create a request, initialize one or more OSD ops, attach payload storage, allocate messages, map the object through the current OSD map, send through the target `ceph_osd` connection, wait or receive callbacks, and remap/resend when maps or backoffs require it. Linger requests stay registered across reconnects and map changes.

## Dependencies
Includes bit operations, completion, kref, mempool, rbtrees, refcounts, ktime, and Ceph `types.h`, `osdmap.h`, `messenger.h`, `msgpool.h`, `auth.h`, and `pagelist.h`.

## Integration Points
Embedded by `ceph_client`, used by CephFS data IO, RBD, class calls, object locking, and monitor map update handling.

## Risks
Request lifetime, map epoch barriers, resend rules, and per-OSD locking are subtle. Payload length/alignment mismatches can corrupt IO. Sparse-read extent arrays can reallocate. Watch/notify callbacks must tolerate reconnect and error paths.

## Test/Build Signals
Build signals include missing request helper symbols. Runtime tests should cover reads/writes, multi-op requests, map updates, request aborts/timeouts, sparse reads, class calls, watch reconnects, notify acks, and mempool fallback paths.
