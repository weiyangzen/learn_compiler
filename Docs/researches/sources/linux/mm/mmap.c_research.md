# Research: sources/linux/mm/mmap.c

## Purpose

`mmap.c` implements core virtual-memory mapping management: `brk`, `mmap`, `munmap`, deprecated `remap_file_pages`, anonymous `brk` mappings, VMA lookup, unmapped-area selection, stack expansion, exit-time mapping teardown, special mappings, mmap sysctls, memory reserve initialization, and address-space duplication during fork. It is the central coordinator for creating, removing, finding, and copying VMAs.

## Important APIs/Data Structures

- Syscalls and wrappers: `brk`, `mmap_pgoff`, `old_mmap`, `munmap`, `remap_file_pages`, `ksys_mmap_pgoff()`, `do_mmap()`, `vm_munmap()`, and `vm_brk_flags()`.
- VMA lookup and address selection: `find_vma()`, `find_vma_intersection()`, `find_vma_prev()`, `vm_unmapped_area()`, `generic_get_unmapped_area()`, `generic_get_unmapped_area_topdown()`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `__get_unmapped_area()`, and `mm_get_unmapped_area()`.
- Lifecycle helpers: `exit_mmap()`, `tear_down_vmas()`, `dup_mmap()`, `mmap_init()`, `_install_special_mapping()`, and `vma_set_page_prot()`.
- Key structures include `struct mm_struct`, `struct vm_area_struct`, `struct vma_iterator`, `struct vm_unmapped_area_info`, `struct mmu_gather`, `struct unmap_desc`, `struct vm_special_mapping`, maple tree `mm_mt`, `vm_flags_t`, and `vma_flags_t`.
- Important policy inputs include `RLIMIT_DATA`, `RLIMIT_MEMLOCK`, overcommit sysctls, `max_map_count`, `READ_IMPLIES_EXEC`, `MAP_*`, `PROT_*`, `VM_*`, file modes, memfd seals, hugetlb state, stack guard gap, and userfaultfd lists.

## Control Flow

`brk()` takes the mmap write lock, validates the requested program break against minimum break and data rlimit, handles page-aligned no-op changes, shrinks with `do_vmi_align_munmap()`, or grows after checking unmapped space, mlock limits, and stack guard gap. On success it updates `mm->brk`, completes userfaultfd unmap notifications, and prefaults if future mappings are locked.

`do_mmap()` is the main mapping creator once the caller holds the mmap write lock. It validates length and offset overflow, map count, execute-only pkeys, protection and mapping flags, file access modes, noexec mounts, append-only and swapfile restrictions, anonymous mapping modes, hugetlb/noreserve behavior, mlock permissions, future lock limits, and memfd seals. It obtains or validates a target address through `__get_unmapped_area()`, rejects `MAP_FIXED_NOREPLACE` collisions, calls `mmap_region()`, and reports whether the new range should be populated.

`ksys_mmap_pgoff()` turns file descriptors or anonymous hugetlb requests into a `struct file *`, aligns hugetlb lengths, calls `vm_mmap_pgoff()`, and drops the file reference. `mmap_pgoff` and `old_mmap` are syscall front ends.

Unmapped-area helpers build `vm_unmapped_area_info` searches for bottom-up or top-down layouts, apply minimum mmap address and stack guard placement, and delegate to file or architecture hooks when needed. VMA lookup helpers use maple-tree operations and export `find_vma()` and `find_vma_intersection()`.

`munmap()` strips tags and calls `__vm_munmap()` through `vm_munmap()` or the syscall wrapper. `remap_file_pages()` emulates the deprecated syscall by validating a shared file-backed contiguous range under the read lock, doing the security check outside locks, reacquiring the write lock, revalidating that the VMA/file/flags did not change, and remapping with `do_mmap()` using fixed shared flags.

`exit_mmap()` releases MMU notifiers, unmaps all VMAs with a full-mm `mmu_gather`, marks the mm as OOM-skippable, clears the maple tree in RCU mode, frees page tables, finishes TLB gathering, detaches and removes VMAs, destroys the tree, and drops the mmap write lock. `dup_mmap()` copies an old address space during fork by duplicating the maple tree, cloning each VMA except `VM_DONTCOPY`, copying policies, anon-vma state, userfaultfd state, file interval-tree links, and page tables, then rolling back the partially built tree on failure.

Special mappings are installed by `_install_special_mapping()`, which allocates a VMA, sets `VM_DONTEXPAND` and soft-dirty state, assigns special vm operations/private data, inserts the VMA, accounts stats, and emits a perf mmap event. Initialization registers mmap sysctls, initializes committed-as counters and VMA state, and sets admin/user reserve defaults with memory-hotplug recalculation.

## Dependencies

This file depends on most of core MM: VMA management and maple-tree iterators, page tables and TLB gathering, userfaultfd, hugetlb, shmem, memfd seals, rmap, KSM, khugepaged, mempolicy, overcommit accounting, LSM hooks, audit, perf events, uprobe hooks, file and inode APIs, sysctls, memory hotplug notifiers, architecture mmap layout hooks, cache/TLB helpers, pkeys, and local `internal.h`.

## Integration Points

`mmap.c` sits underneath user-visible mapping syscalls and many in-kernel helpers. It integrates with `mprotect.c` through `vma_set_page_prot()`, with `mremap.c` and munmap internals through VMA splitting/unmapping, with `mseal.c` through fixed mapping and unmap restrictions, with `mmu_notifier.c` and `mmu_gather.c` during teardown, with filesystems through `file->f_op->mmap()` and mapping interval trees, and with fork/exit through `dup_mmap()` and `exit_mmap()`.

## Risks

- Address, length, and pgoff overflow checks are security-critical for both file and anonymous mappings.
- Fixed mappings and munmap/remap paths must respect sealed ranges; otherwise `mseal()` guarantees can be bypassed.
- VMA splitting/merging can invalidate iterators and VMA pointers, so callers must refresh state after operations that modify the tree.
- File-backed mappings must enforce write/read modes, noexec mounts, append-only files, swapfiles, and memfd seals before exposing VMAs.
- `dup_mmap()` has many rollback points; leaked file refs, policies, anon_vmas, or page tables would corrupt fork failure handling.
- `exit_mmap()` ordering must notify secondary MMUs before freeing page tables and must flush TLBs before freeing pages.
- Stack expansion and stack guard gap checks prevent accidental collision between growing stacks and neighboring mappings.

## Test/Build Signals

Build signals include hugetlb, shmem, memfd, userfaultfd, KSM, khugepaged, mempolicy, perf, audit, sysctl, memory hotplug, pkeys, old mmap syscall compatibility, and architecture mmap layout variants. Runtime signals include mmap/munmap/brk stress, `MAP_FIXED_NOREPLACE`, locked and populated mappings, file permission failures, noexec enforcement, memfd seal checks, fork/exit under allocation failure, special mappings such as vDSO-like regions, deprecated `remap_file_pages()`, stack growth near guard gaps, and no map-count, lockdep, or debug-VM warnings.
