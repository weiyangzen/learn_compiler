# Research: sources/linux/fs/netfs/read_collect.c

## Purpose
`read_collect.c` collects completed read subrequests, unlocks or marks folios, handles cache copy-to-cache decisions, assesses request completion, and triggers read retries or final completion callbacks.

## Important APIs/Data Structures
- Provides `netfs_read_collection()`, `netfs_read_collection_worker()`, `netfs_read_subreq_progress()`, `netfs_read_subreq_terminated()`, `netfs_cancel_read()`, and `netfs_cache_read_terminated()`.
- Uses collector note bits such as `HIT_PENDING`, `BUFFERED`, `NEED_RETRY`, `COPY_TO_CACHE`, and `ABANDON_SREQ`.
- Operates on `struct netfs_io_request`, stream 0 subrequest list, rolling buffer folio queues, and direct bvecs.

## Control Flow
The collector walks the front of the read stream, advances collected positions, clears short unread tails, marks folios uptodate, attaches copy-to-cache markers, unlocks folios, consumes completed subrequests, and pauses on in-progress or retry-needed entries. Failures mark request/stream error and abandon ranges. Retry-needed entries call `netfs_retry_reads()`. Once all subrequests are queued and consumed, final assessment updates DIO pages or single-read state, calls completion hooks, accounts bytes, clears `IN_PROGRESS`, drops subrequests, unlocks abandoned folios, and finishes deprecated PG_private_2 cache copies.

## Dependencies
Depends on folio/pagecache APIs, rolling buffer deletion, `read_retry.c`, `read_pgpriv2.c`, `misc.c` wait/wake helpers, task I/O accounting, tracepoints, and filesystem-provided issue/prepare callbacks.

## Integration Points
Read issue paths call `netfs_read_subreq_terminated()` or `netfs_cache_read_terminated()` from network/cache completion. `objects.c` assigns this collector to read origins. `read_single.c` uses the same completion machinery for monolithic objects.

## Risks
Source contains a duplicated `if (front->start + transferred >= rreq->cleaned_to + fsize ||` line, which is a strong build-risk signal. Collector correctness depends on ordered list publication and in-progress flag barriers. Folio unlock decisions mix buffered, direct, cache-copy, and no-unlock cases; mistakes can leave folios locked or expose incomplete data. Cache read failures are converted into network retries, while server failures become permanent.

## Test/Build Signals
Build should catch the duplicated conditional if raw source is compiled. Runtime signals include read statistics, trace events for collected folios/subrequests, successful short-read tail zeroing, cache-read fallback to server, DIO `ki_complete`, and no locked-folio warnings after errors.
