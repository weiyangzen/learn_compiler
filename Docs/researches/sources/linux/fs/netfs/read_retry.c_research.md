# Research: sources/linux/fs/netfs/read_retry.c

## Purpose
`read_retry.c` retries failed or partial read subrequests. It can reissue unchanged subrequests or renegotiate request sizing, switch failed cache reads to server downloads, split/merge remaining spans, and abandon unrecoverable tails.

## Important APIs/Data Structures
- Provides `netfs_retry_reads()` and `netfs_unlock_abandoned_read_pages()`.
- Internal helpers `netfs_reissue_read()` and `netfs_retry_read_subrequests()`.
- Uses stream 0 subrequest list, `NETFS_SREQ_NEED_RETRY`, `NETFS_SREQ_FAILED`, `NETFS_SREQ_BOUNDARY`, retry counters, and iterator limiting.

## Control Flow
`netfs_retry_reads()` marks the request retrying, waits for all in-progress subrequests in the read stream to quiesce, clears retrying, and rebuilds/reissues retryable subrequests. If no prepare/cache renegotiation is needed, it resets iterators and resubmits each retryable subrequest. Otherwise it walks contiguous retry spans, changes source to server download, calls filesystem `prepare_read()`, truncates iterators to negotiated lengths, reuses or allocates subrequests, and discards superfluous entries. On allocation/prep failure it marks remaining retryable entries failed. Abandoned read pages are unlocked after final completion.

## Dependencies
Depends on `misc.c` wait/reset helpers, `objects.c` allocation/refcounting, `iterator.c` segment limiting, filesystem `prepare_read`/`issue_read`/`retry_request` callbacks, and read collector state.

## Integration Points
Called by `read_collect.c` when front subrequests request retry. It is central to cache-miss fallback and network short-read recovery for netfs clients.

## Risks
The retry algorithm mutates subrequest starts, lengths, iterators, flags, and list membership while preserving already-transferred data. Mistakes can skip data, duplicate data, or violate boundary markers. `netfs_alloc_subrequest()` is assumed to return a valid object in most retry paths; allocation failure handling is partial. Retry waits must not deadlock with completions that need collector progress.

## Test/Build Signals
Runtime signals include retry counters, trace `resubmit/retry/superfluous` events, successful cache-read fallback to server, partial read recovery, and no locked abandoned pages after final failure.
