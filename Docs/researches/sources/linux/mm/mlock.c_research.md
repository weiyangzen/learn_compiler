# Research: sources/linux/mm/mlock.c

## Purpose

`mlock.c` implements memory locking and unlocking for VMAs and folios. It backs the `mlock(2)`, `mlock2(2)`, `munlock(2)`, `mlockall(2)`, and `munlockall(2)` syscalls, maintains folio unevictable/mlocked state, batches LRU transitions, enforces `RLIMIT_MEMLOCK` and capabilities, and accounts locked shared-memory objects against user counts.

## Important APIs and Data Structures

- `can_do_mlock()` checks whether the caller has nonzero `RLIMIT_MEMLOCK` or `CAP_IPC_LOCK`.
- `struct mlock_fbatch` is a per-CPU local-lock protected `folio_batch` used for deferred LRU transitions.
- `mlock_folio()`, `mlock_new_folio()`, and `munlock_folio()` update folio mlocked state and enqueue batched LRU work.
- `mlock_drain_local()`, `mlock_drain_remote()`, and `need_mlock_drain()` flush per-CPU mlock batches.
- `mlock_pte_range()` is the page-table walker callback that locks or unlocks resident folios in a VMA range.
- `mlock_fixup()` changes VMA flags, splits/merges VMAs through `vma_modify_flags()`, updates `mm->locked_vm`, and walks resident pages.
- `apply_vma_lock_flags()`, `do_mlock()`, and `apply_mlockall_flags()` implement range and process-wide policy.
- `user_shm_lock()` and `user_shm_unlock()` account `SHM_LOCK`/hugetlb shared memory against `struct ucounts`.

## Control Flow

Folio-level locking is batched. `mlock_folio()` sets `PG_mlocked`, adjusts `NR_MLOCK` and unevictable events, takes a folio reference, and stores a tagged folio pointer in the local batch. `mlock_folio_batch()` decodes whether the entry is an existing LRU folio, a new folio, or a munlock request, then calls `__mlock_folio()`, `__mlock_new_folio()`, or `__munlock_folio()` under the correct `lruvec` lock. These helpers move folios between normal and unevictable LRU state, maintain `mlock_count`, and update VM events.

For range syscalls, `do_mlock()` normalizes the address range, verifies permission and resource limits, takes `mmap_write_lock_killable()`, subtracts already-locked overlap from limit checks when needed, and calls `apply_vma_lock_flags()`. That function walks contiguous VMAs in the range and calls `mlock_fixup()` to update flags. `mlock_fixup()` skips unsupported or secretmem VMAs, modifies VMA boundaries/flags, updates `mm->locked_vm`, and calls `mlock_vma_pages_range()` unless both old and new flags are already locked.

`mlock_vma_pages_range()` temporarily communicates an mlock transition with a `VM_IO` bit while the mmap write lock is held, drains LRU additions, walks resident PTEs with `mlock_pte_range()`, then clears the temporary bit. The PTE callback handles PMD-mapped THPs, present PTEs, large-folio batching, zone-device exclusions, and whether large folios are fully covered before mlocking.

`mlockall()` validates `MCL_*` flags, checks limits for `MCL_CURRENT`, updates `mm->def_flags` for `MCL_FUTURE`, applies current VMA flags when requested, and populates pages if needed. `munlockall()` clears the process-wide locking flags. Shared-memory locking uses a separate spinlock and ucounts limit accounting rather than `mm->locked_vm`.

## Dependencies

This file depends on LRU and lruvec helpers, folio flags and statistics, pagewalk, VMA iterators and VMA modification APIs, mempolicy, hugetlb, secretmem, memcontrol, rmap-visible flag ordering, syscalls/uaccess support, rlimits, capabilities, and scheduler/user accounting.

## Integration Points

- Syscall ABI: `mlock`, `mlock2`, `munlock`, `mlockall`, and `munlockall`.
- Page fault and folio allocation paths can call `mlock_new_folio()` or `mlock_folio()` when mapping locked VMAs.
- Reclaim and vmscan rely on `PG_mlocked`/`PG_unevictable` and unevictable LRU placement.
- VMA management integrates through `vma_modify_flags()`, `VMA_ITERATOR`, and `mm->def_flags`.
- System V shared memory and hugetlb shared memory use `user_shm_lock()` and `user_shm_unlock()`.

## Risks

The main risks are double-counting or undercounting `mlock_count`, stale per-CPU batches, and races with reclaim, migration, page faults, and VMA flag transitions. Large folios require special care because partially mapped folios can be munlocked but should only be mlocked when fully covered by a locked VMA. The temporary `VM_IO` signaling in `mlock_vma_pages_range()` is subtle and protects against rmap walkers incrementing `mlock_count` during a VMA transition. Resource-limit calculations must subtract already locked overlap, and POSIX error remapping converts some population failures.

## Test and Build Signals

Build coverage should include THP/large folios, hugetlb, memcg, secretmem, and shared memory. Runtime signals include `NR_MLOCK`, unevictable VM events, correct `RLIMIT_MEMLOCK` and `CAP_IPC_LOCK` behavior, `mlock2(MLOCK_ONFAULT)`, `mlockall(MCL_CURRENT|MCL_FUTURE|MCL_ONFAULT)`, munlock of partial ranges requiring VMA splits, large-folio mlock/munlock behavior, remote drain after CPU offline, and shared-memory lock accounting via ucounts.
