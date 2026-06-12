# Research: sources/linux/fs/netfs/write_retry.c

## Purpose
`write_retry.c` retries incomplete write subrequests for one or both netfs write streams. It can reissue existing subrequests, renegotiate write sizes, split remaining ranges, and allocate additional subrequests.

## Important APIs/Data Structures
- Provides `netfs_retry_writes()`.
- Internal `netfs_retry_write_stream()` processes one `struct netfs_io_stream`.
- Uses `NETFS_SREQ_NEED_RETRY`, `NETFS_SREQ_FAILED`, `NETFS_SREQ_BOUNDARY`, retry counters, stream `prepare_write`, `sreq_max_len`, `sreq_max_segs`, and iterator limiting.

## Control Flow
`netfs_retry_writes()` marks the request retrying, waits for all active streams to quiesce, clears retrying, and then retries streams with `need_retry`. For a stream without `prepare_write`, retry simply resets the iterator, gets a subrequest ref, and reissues. With prepare hooks, the code walks contiguous retry spans, resets source iterators, renegotiates max write size, resizes/reuses existing subrequests, discards excess entries if fewer are needed, or allocates/splits new subrequests until the remaining span is covered. Upload streams may call netfs `retry_request()` before reissue.

## Dependencies
Depends on `misc.c` wait/reset helpers, `write_issue.c` reissue/dispatch APIs, `objects.c` subrequest allocation/refcounting, `iterator.c` segment limiting, and filesystem/cache prepare/write callbacks.

## Integration Points
Called by `write_collect.c` when a front write subrequest is short or marked retryable. It serves both server upload and cache write streams.

## Risks
Retry code mutates list entries while preserving ordering and boundary flags; errors can duplicate or skip write ranges. There is no explicit allocation-failure branch after `netfs_alloc_subrequest()` in the split path, relying on the allocator's sleep-until-success behavior. Content-encryption/RMW retry support is noted as TODO, so encrypted netfs integrations would need additional logic.

## Test/Build Signals
Runtime signals include `netfs_n_wh_retry_write_req`, `netfs_n_wh_retry_write_subreq`, trace `retry/split/discard` events, successful recovery from short server/cache writes, and no stuck `NETFS_RREQ_RETRYING` waits.
