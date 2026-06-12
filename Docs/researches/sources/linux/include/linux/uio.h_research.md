# Research: sources/linux/include/linux/uio.h

## Purpose
This header defines kernel-side vectored I/O iterators and helpers for copying, pinning, extracting, and importing user/kernel/page-backed I/O buffers.

## Important APIs/Data Structures
Core types are `struct kvec`, `enum iter_type`, `struct iov_iter`, `struct iov_iter_state`, and `struct uio_meta`. Important APIs include iterator initialization (`iov_iter_init`, `iov_iter_kvec`, `iov_iter_bvec`, `iov_iter_xarray`, `iov_iter_ubuf`), movement (`iov_iter_advance`, `iov_iter_revert`, save/restore), copy helpers, page extraction helpers, and import helpers for userspace iovecs.

## Control Flow
Inline helpers dispatch by `iter_type`, especially for UBUF overlays. Copy wrappers validate sizes with `check_copy_size`, call underscored implementations, and revert iterator progress on short full-copy attempts. Page extraction reports whether user-backed iterators will pin pages.

## Dependencies
It depends on kernel, MM, ucopy-size, UAPI iovec definitions, pages, folios, xarrays, bio vectors, and scatter-gather tables.

## Integration Points
The VFS, block layer, networking, direct I/O, splice-like paths, and device drivers use `iov_iter` as the common cursor over heterogeneous buffers.

## Risks
Incorrect `count`, `nr_segs`, or `iov_offset` handling can corrupt iterator state. `iov_length` is unsafe before segment lengths are validated. Pinning semantics matter for DMA and fork interactions.

## Test/Build Signals
Build coverage spans VFS, block, networking, and architecture uaccess code. Runtime signals include short-copy behavior, nofault paths, iterator revert tests, direct I/O, and page extraction tests.
