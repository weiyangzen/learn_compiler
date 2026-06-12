# Research: sources/linux/mm/madvise.c

## Purpose

`madvise.c` implements the `madvise(2)` and `process_madvise(2)` system calls and the internal machinery for applying memory-management advice to VMA ranges. It handles VMA policy flag changes, page reclamation hints, lazy free, discard, prefetch/populate, KSM and THP advice, guard-page marker installation/removal, memory failure injection, process-vector advice, and anonymous VMA naming.

## Important APIs And Data Structures

- `struct madvise_behavior` is the central per-operation state: target mm, behavior, TLB gather pointer, selected lock mode, optional anon name, current range, current/previous VMA, and whether the mmap lock was dropped.
- `struct madvise_behavior_range` stores the active `[start, end)` range, which is narrowed per VMA while walking.
- `enum madvise_lock_mode` distinguishes no lock, mmap read lock, mmap write lock, and opportunistic VMA read lock.
- `struct madvise_walk_private` passes TLB state and pageout/cold mode into page walkers.
- Public entry points are `do_madvise()`, `SYSCALL_DEFINE3(madvise)`, `SYSCALL_DEFINE5(process_madvise)`, and `set_anon_vma_name()` when anonymous VMA naming is enabled.
- Major internal operations include `madvise_willneed()`, `madvise_cold()`, `madvise_pageout()`, `madvise_free_single_vma()`, `madvise_dontneed_single_vma()`, `madvise_remove()`, `madvise_populate()`, `madvise_guard_install()`, `madvise_guard_remove()`, `madvise_vma_behavior()`, and `madvise_walk_vmas()`.

## Control Flow

`do_madvise()` first validates behavior, page alignment, rounded length, and address overflow through `madvise_should_skip()`. It initializes `struct madvise_behavior`, chooses a lock with `madvise_lock()`, optionally starts batched TLB gathering for `MADV_DONTNEED`, `MADV_DONTNEED_LOCKED`, and `MADV_FREE`, then calls `madvise_do_behavior()` and releases resources.

`madvise_do_behavior()` handles memory failure injection as a special no-lock path. Other paths untag the start address for the target mm, compute the aligned range, start a block plug, and either populate pages directly (`MADV_POPULATE_READ`/`MADV_POPULATE_WRITE`) or call `madvise_walk_vmas()`.

`madvise_walk_vmas()` applies advice VMA by VMA, recording unmapped gaps as `-ENOMEM` while still processing mapped subranges. For selected single-VMA behaviors, it first attempts `lock_vma_under_rcu()` and uses a VMA read lock if the range, userfaultfd, process, and anon-vma requirements are compatible. Otherwise it falls back to the mmap lock mode chosen earlier. If an operation drops the mmap lock, the walker forgets cached VMA pointers and refinds the range.

`madvise_vma_behavior()` dispatches behavior. Some operations act on pages immediately: `MADV_REMOVE` punches a file hole, `MADV_WILLNEED` schedules swapin or file readahead, `MADV_COLD` deactivates pages, `MADV_PAGEOUT` isolates and reclaims pages, `MADV_FREE` marks anonymous pages lazyfree, `MADV_DONTNEED` zaps mappings, `MADV_COLLAPSE` calls the THP collapse path, and guard install/remove manipulate PTE markers. Other operations update VMA flags through `madvise_update_vma()`, including read-ahead policy, fork/dump behavior, KSM, THP, wipe-on-fork, and anonymous names.

`process_madvise()` imports a user iovec, resolves a pidfd, obtains the target mm with ptrace-mode checks, restricts remote processes to non-destructive behaviors, requires `CAP_SYS_NICE` for remote advice, and then calls `vector_madvise()`. The vector path keeps one lock/TLB context around multiple ranges and returns the number of bytes processed on partial success.

## Dependencies

The file depends on VMA and maple-tree iteration, mmap and VMA locks, page-table walking, folios, LRU and reclaim helpers, TLB gather, mmu notifiers, userfaultfd removal notifications, hugetlb, THP, KSM, shmem/swap, file `fadvise` and `fallocate`, blk plugs, pidfd/task/mm access checks, uio import, capabilities, architecture address untagging, memory failure handling, and anonymous VMA name reference counting.

Configuration gates include `CONFIG_SWAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_KSM`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ANON_VMA_NAME`, and 64-bit sealed-VMA restrictions.

## Integration Points

- The syscall table reaches this file through `madvise` and `process_madvise`.
- KSM advice delegates to `ksm_madvise()`, and THP advice delegates to `hugepage_madvise()` or `madvise_collapse()`.
- Reclaim paths are used through `folio_deactivate()`, `folio_isolate_lru()`, and `reclaim_pages()`.
- `MADV_DONTNEED`/`MADV_FREE` integrate with zap and lazyfree logic, userfaultfd remove events, mmu notifiers, and batched TLB flushing.
- File-backed advice integrates with `vfs_fadvise()` and `vfs_fallocate()` after taking a file reference and dropping the mmap lock.
- Remote advice integrates with pidfd lookup, ptrace access policy, and capability checks.
- `set_anon_vma_name()` is an internal interface for assigning names to anonymous or anonymous-shmem mappings.

## Risks

- Lock selection is behavior-specific. Adding a behavior with the wrong lock mode can violate VMA mutation, page-walk, userfaultfd, or anon-vma preparation requirements.
- Several operations intentionally drop and reacquire `mmap_lock`; all cached VMA pointers are invalid after that point.
- Page reclaim and lazyfree paths manipulate PTE young/dirty state, TLB entries, folio mapcounts, large folio splitting, and LRU isolation. Incorrect batching can leak dirty state or reclaim shared pages unexpectedly.
- Guard-page installation races with page faults and khugepaged, so it retries after zapping but may return a restart request.
- Remote `process_madvise()` must stay non-destructive except for allowed local cases to avoid turning advice into a cross-process data-loss primitive.
- Sealed VMA checks restrict discard operations only in specific anonymous read-only cases; behavior changes here affect `mseal()` security semantics.

## Test And Build Signals

- Build coverage should include swap/no-swap, THP on/off, KSM on/off, memory failure on/off, anonymous VMA names, and 64-bit sealed VMA support.
- Syscall tests should cover invalid alignment, zero length, overflow, unmapped gaps, each valid behavior, partial vector success, and `process_madvise()` permission failures.
- Page-behavior tests should validate `MADV_COLD`, `MADV_PAGEOUT`, `MADV_FREE`, `MADV_DONTNEED`, `MADV_REMOVE`, and populate modes across anonymous, file-backed, shmem, hugetlb, locked, PFNMAP, and THP/large-folio mappings.
- Integration tests should check KSM and THP flag updates, userfaultfd remove notifications, guard marker fault behavior, remote-process restrictions, and mmap-lock drop/retry paths.
