# Research: sources/linux/mm/mincore.c

## Purpose

`mincore.c` implements the `mincore(2)` system call, which reports whether pages in a userspace address range are resident enough that an access would not require page-in I/O at the time of the check. The implementation walks the current process's VMAs and page tables, checks page-cache and swap-cache state for unmapped file ranges, and returns one byte per queried page.

## Important APIs and Data Structures

- `SYSCALL_DEFINE3(mincore)` is the syscall entry point.
- `do_mincore()` processes one VMA-bounded chunk while the caller holds `mmap_read_lock()`.
- `mincore_walk_ops` drives `walk_page_range()` with `mincore_pte_range()`, `mincore_unmapped_range()`, and `mincore_hugetlb()`.
- `mincore_page()` checks a file mapping's page-cache entry and tmpfs swap shadow/value entries.
- `mincore_swap()` checks whether a swap entry has an uptodate folio in swap cache, with special handling for shmem and non-swap migration/hwpoison markers.
- `can_do_mincore()` gates page-cache visibility to reduce side-channel exposure.

## Control Flow

The syscall strips address tags, requires page-aligned `start`, checks the user range and output vector, computes the number of pages, and allocates a temporary kernel page for batched output. It then loops over at most `PAGE_SIZE` vector entries at a time. Each iteration takes the current mm's read mmap lock, calls `do_mincore()`, drops the lock, and copies the produced bytes to userspace.

`do_mincore()` locates the VMA containing the current address. If no VMA exists it returns `-ENOMEM`. If the VMA is not allowed by `can_do_mincore()`, the implementation fills the vector with ones for that VMA chunk instead of exposing page-cache residency. Otherwise it calls `walk_page_range()`.

The PTE walker treats PMD-mapped THPs as resident, maps and locks PTEs for base-page ranges, marks present PTEs resident, resolves swap PTEs through `mincore_swap()`, and for none/marker PTEs calls `__mincore_unmapped_range()`. Unmapped file-backed ranges consult the page cache at the corresponding file offset; anonymous unmapped ranges report nonresident. Hugetlb entries are marked resident unless none/marker.

## Dependencies

This file depends on pagewalk, page table helpers, swap and swap-cache helpers, shmem mapping detection, filemap/xarray entries, hugetlb helpers, access_ok/copy_to_user, VMA lookup, inode permission checks, and `internal.h`/`swap.h` MM internals.

## Integration Points

- Userspace consumes the public `mincore(2)` ABI.
- Filesystem/page-cache residency is queried through `filemap_get_entry()` and mapping indexes from `linear_page_index()`.
- Tmpfs/shmem swapped-out file pages are handled by interpreting value entries as swap entries.
- Swap and migration/hwpoison entry interpretation reuses softleaf/swap helpers.
- Page-table walking integrates with THP, hugetlb, PTE markers, and retry-on-unmapped-PTE behavior through `ACTION_AGAIN`.

## Risks

Residency can become stale immediately after it is sampled; the syscall documents that only locked pages are guaranteed to remain resident. The permission gate in `can_do_mincore()` is security-sensitive because file page-cache residency can be a side channel. Swap-cache lookups, shmem value entries, migration markers, hwpoison markers, and PTE markers must be classified carefully to avoid false residency or information leaks. The walker must maintain the output-vector pointer exactly across holes, huge pages, retries, and VMA chunk boundaries.

## Test and Build Signals

Build coverage should include swap enabled/disabled, shmem/tmpfs, hugetlb, THP, PTE markers, and architectures where PTE mapping can fail and request `ACTION_AGAIN`. Runtime tests should cover anonymous memory, file-backed private/shared mappings, inaccessible file mappings, tmpfs swapped pages, swap-cache residency, huge pages, non-page-aligned input returning `-EINVAL`, invalid address ranges returning `-ENOMEM`, invalid output vectors returning `-EFAULT`, and long ranges that require multiple temporary-buffer iterations.
