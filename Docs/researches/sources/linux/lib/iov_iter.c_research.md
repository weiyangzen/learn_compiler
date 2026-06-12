# Research: sources/linux/lib/iov_iter.c

## Purpose
This file implements the core `iov_iter` data movement, advancement, page extraction, and user iovec import machinery. It is the generic iterator engine used by read/write, filesystem, block, networking, splice, DAX, and page-cache paths to represent buffers from user memory, kernel vectors, bio vectors, folio queues, xarrays, or discard sinks.

## Important APIs and Data Structures
- Initialization APIs: `iov_iter_init()`, `iov_iter_kvec()`, `iov_iter_bvec()`, `iov_iter_folio_queue()`, `iov_iter_xarray()`, `iov_iter_discard()`, and `import_ubuf()`.
- Copy APIs: `_copy_to_iter()`, `_copy_from_iter()`, `_copy_from_iter_nocache()`, `copy_page_to_iter()`, `copy_page_from_iter()`, `iov_iter_zero()`, and optional machine-check/flushcache variants.
- Position APIs: `iov_iter_advance()`, `iov_iter_revert()`, `iov_iter_restore()`, `iov_iter_single_seg_count()`, `iov_iter_alignment()`, and `iov_iter_gap_alignment()`.
- Page APIs: `iov_iter_get_pages2()`, `iov_iter_get_pages_alloc2()`, `iov_iter_extract_pages()`, and `iov_iter_extract_bvecs()`.
- Import APIs: `iovec_from_user()`, `__import_iovec()`, and `import_iovec()`.
- Core data structures include `struct iov_iter`, `struct iovec`, `struct kvec`, `struct bio_vec`, `struct folio_queue`, `struct page`, `struct folio`, `struct xarray`, and `struct iov_iter_state`.

## Control Flow
Copy operations validate iterator direction, invoke `might_fault()` for user-backed iterators, and dispatch through `iterate_and_advance()` with user-copy callbacks or kernel `memcpy()` callbacks. Page-copy helpers map pages or folios with local kmap, copy segment by segment, and stop on short copies. Advancement and reversion specialize by iterator type: ubuf and xarray adjust offsets directly, iovec/kvec and bvec walk segment arrays, folioq walks queue slots, and discard only changes count.

User import first copies iovec arrays from userspace, supports compat and native layouts, validates segment lengths and `access_ok()`, caps total length to `MAX_RW_COUNT`, and initializes either `ITER_UBUF` for a single segment or `ITER_IOVEC` for multiple segments. Page extraction dispatches by iterator kind: user-backed iterators pin pages, kvec/bvec/folioq/xarray iterators list pages without taking user pins, and discard is rejected.

## Dependencies
The file depends on user access and instrumentation headers, `uio`, `bvec`, `pagemap`, `highmem`, `vmalloc`, `splice`, `compat`, `scatterlist`, and `iov_iter` declarations. It relies on GUP/pinning functions, xarray iteration, folio helpers, raw user-copy primitives, fault injection, and optional architecture support for copy-machine-check and flushcache paths.

## Integration Points
System-call import paths use `import_iovec()` and `import_ubuf()` before VFS or subsystem I/O. Filesystems and block paths use page extraction and bvec conversion to build bios or direct I/O. DAX and persistent-memory paths integrate through copy-machine-check and flushcache variants. Callers that extract or pin pages must use `iov_iter_extract_will_pin()` semantics from the broader iterator API to choose cleanup behavior.

## Risks
Direction mistakes are guarded by WARNs but can produce zero-byte copies. Iterator advancement mutates state, so callers must save and restore explicitly when retrying. User-backed extraction pins pages and requires matching unpin cleanup; non-user iterators generally do not take extra references, so callers must ensure backing storage remains alive. Reversion beyond the start of ubuf/xarray is a BUG. Compat import and access validation must stay aligned with syscall ABI expectations.

## Test/Build Signals
Build coverage varies with `CONFIG_ARCH_HAS_COPY_MC`, `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`, and compat support. Runtime test signals include short-copy behavior, GUP/pin failures, usercopy fault injection via `should_fail_usercopy()`, WARNs on invalid iterator direction, and filesystem/block tests that exercise direct I/O, splice, DAX, and vectored read/write paths.
