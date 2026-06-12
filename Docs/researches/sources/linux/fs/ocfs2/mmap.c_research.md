# Research: sources/linux/fs/ocfs2/mmap.c

## Purpose
Implements OCFS2 mmap fault and writable-page fault handling for clustered files, ensuring page faults and `page_mkwrite` coordinate with OCFS2 inode locks, allocation serialization, and signal blocking.

## Important APIs/data structures
- `ocfs2_mmap_prepare()` installs OCFS2 VM operations after refreshing atime under inode locking.
- `ocfs2_fault()` wraps `filemap_fault()` with OCFS2 signal blocking.
- `ocfs2_page_mkwrite()` handles write faults by taking cluster metadata locks and `ip_alloc_sem`.
- `__ocfs2_page_mkwrite()` uses `ocfs2_write_begin_nolock()` and `ocfs2_write_end_nolock()` to allocate and prepare the full page or final partial page.
- `ocfs2_file_vm_ops` provides `.fault` and `.page_mkwrite`.

## Control flow
Mmap preparation locks the inode for atime update, unlocks it, and assigns OCFS2 VM ops. Read faults block signals and delegate to the page cache. Write faults start a pagefault section, block signals, take an exclusive OCFS2 inode lock to block remote truncates, take `ip_alloc_sem` for extent-tree and size serialization, verify the folio still belongs to the mapping and is uptodate and inside i_size, then run the no-lock write begin/end pair to allocate backing storage. The VM receives retry/no-page, locked-page, or converted error results.

## Dependencies
This file depends on Linux VFS mmap, page cache, folio, signal, and superblock pagefault APIs. OCFS2 dependencies include address-space write helpers, DLM inode locks, file helpers, inode private state, superblock state, and tracepoints.

## Integration points
OCFS2 file mmap setup calls `ocfs2_mmap_prepare()`. Write fault allocation shares logic with regular buffered writes through `ocfs2_write_begin_nolock()` and `ocfs2_write_end_nolock()`. Inode locking coordinates with remote truncate/downconvert behavior described by the DLM glue code.

## Risks
The folio can be truncated, invalidated, or remapped while faults race with remote cluster operations, so mapping/uptodate/i_size checks intentionally return retry-style results. The code must hold the inode lock and allocation semaphore in the same order as other write/truncate paths. `BUG_ON(err != len)` assumes write-end completes the whole prepared range. `ocfs2_mmap_prepare()` currently returns success even if the atime lock path failed after logging, so callers should not treat it as strong validation.

## Test/build signals
Build requires current VM fault and `vm_area_desc` APIs plus OCFS2 no-lock write helpers. Runtime tests should cover shared writable mmap, write faults on final partial pages, concurrent truncate from another node, ENOSPC during mmap write faults, signal interruption behavior, and mmap on local versus clustered mounts.
