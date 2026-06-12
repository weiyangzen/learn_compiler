# Research: sources/linux/fs/netfs/iterator.c

## Purpose
`iterator.c` provides iterator utilities for netfs direct/unbuffered I/O and subrequest sizing. It can extract user iterators into stable bvec iterators and compute how much data can be submitted while respecting byte and segment limits.

## Important APIs/Data Structures
- Exports `netfs_extract_user_iter()` and `netfs_limit_iter()`.
- Internal limit helpers handle bvec, kvec, xarray, and folio_queue iterator types.
- Uses `struct iov_iter`, `struct bio_vec`, page extraction APIs, xarray traversal, and folio_queue metadata.

## Control Flow
`netfs_extract_user_iter()` validates a user/iovec iterator, allocates bvec storage, extracts pages in batches via `iov_iter_extract_pages()`, builds bvec entries including offsets, advances the original iterator, and initializes the replacement bvec iterator. On early allocation/extraction failure it unpins pages only when cleanup is trustworthy. `netfs_limit_iter()` dispatches by iterator type; each helper skips `start_offset`, walks backing segments, and returns a span capped by `max_size` and `max_segs`.

## Dependencies
Depends on Linux iterator, page extraction, scatterlist/bvec, xarray, folio_queue, and netfs headers. Retry/write code depends on this helper when renegotiated subrequests must respect segment limits.

## Integration Points
`read_retry.c` and `write_retry.c` call `netfs_limit_iter()` to split retried I/O. Direct I/O setup can use `netfs_extract_user_iter()` to decouple request lifetime from the original user iterator.

## Risks
Page extraction cleanup is intentionally conservative after possible buffer overrun warnings, so error handling differs depending on how far extraction proceeded. Segment calculations must match iterator semantics exactly or a retry can submit too much, too little, or misaligned data. `netfs_limit_iter()` ends in `BUG()` for unsupported iterator types.

## Test/Build Signals
Build needs iterator type helpers such as `iov_iter_is_folioq()`. Runtime validation includes direct I/O over iovec/ubuf, retry paths with max segment limits, xarray-backed cache writes, and no WARNs from offset/count overrun checks.
