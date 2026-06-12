# Research: sources/linux/mm/util.c

## Purpose

`util.c` collects general-purpose MM utilities used across the kernel. It provides memory and string duplication helpers, user-memory duplication helpers, VMA-related utility functions, mmap layout randomization, locked-memory accounting, kernel-side mmap wrappers, vmalloc array helpers, folio mapping/copy helpers, overcommit accounting and sysctls, command-line extraction, page provenance/debug utilities, page-offline synchronization, compatibility helpers for new mmap prepare actions, page snapshots, mmap action execution, and sparsemem page-contiguity checks.

## Important APIs/Data Structures

- Allocation helpers include `kstrdup()`, `kstrdup_const()`, `kstrndup()`, `kmemdup_noprof()`, `kmemdup_array()`, `kvmemdup()`, `kmemdup_nul()`, `memdup_user()`, `vmemdup_user()`, `strndup_user()`, and `memdup_user_nul()`.
- VMA and mmap helpers include `vma_is_stack_for_current()`, `vma_set_file()`, `randomize_stack_top()`, `randomize_page()`, `arch_pick_mmap_layout()`, `vm_mmap_pgoff()`, `vm_mmap()`, and `vm_mmap_shadow_stack()`.
- Accounting interfaces include `__account_locked_vm()`, `account_locked_vm()`, `vm_commit_limit()`, `vm_memory_committed()`, and `__vm_enough_memory()`.
- Folio helpers include `folio_anon_vma()`, `folio_mapping()`, `folio_copy()`, `folio_mc_copy()`, and `flush_dcache_folio()` fallback implementation.
- Mmap-prepare compatibility and actions use `compat_set_desc_from_vma()`, `__compat_vma_mmap()`, `compat_vma_mmap()`, `mmap_action_prepare()`, and `mmap_action_complete()`.
- Global knobs include `sysctl_overcommit_memory`, `sysctl_max_map_count`, reserve kbytes values, and `vm_committed_as`.

## Control Flow

The string and memory duplication helpers allocate kernel memory, copy data, and enforce NUL termination where promised. The user variants allocate from `user_buckets`, copy through `copy_from_user()`, and return `ERR_PTR()` on fault or allocation failure.

Mmap layout helpers randomize stack, brk, and mmap bases depending on task personality, rlimits, architecture configuration, and ASLR flags. `vm_mmap()` validates byte offsets, converts to page offset, then `vm_mmap_pgoff()` performs LSM and fsnotify checks, takes `mmap_write_lock`, calls `do_mmap()`, completes userfaultfd unmap notifications, and populates pages when requested.

Locked-memory accounting takes the mmap write lock for public `account_locked_vm()` and delegates to `__account_locked_vm()`, which enforces `RLIMIT_MEMLOCK` unless bypassed. Overcommit accounting checks the selected policy, commit limit, admin reserve, user reserve, and `vm_committed_as`, and reverses speculative accounting on failure.

Compatibility mmap helpers convert between a live VMA and `struct vm_area_desc`, invoke `vfs_mmap_prepare()`, prepare actions, apply descriptor updates back to the VMA, and complete actions including optional `vm_ops->mapped()` and success/error hooks. For MMU builds, action preparation and completion dispatch to remap, io-remap, simple ioremap, or kernel-page mapping helpers; NOMMU builds warn and reject unsupported actions.

## Dependencies

The file uses broad MM, scheduler, security, swap, sysctl, hugetlb, vmalloc, userfaultfd, ELF randomization, personality, random, compatibility, fsnotify, page-idle, and uaccess headers. It relies on local `"internal.h"` and `"swap.h"` for internal MM declarations. Several sections are gated by `CONFIG_SYSCTL`, `CONFIG_MMU`, `CONFIG_ARCH_WANT_DEFAULT_TOPDOWN_MMAP_LAYOUT`, `CONFIG_ARCH_HAS_USER_SHADOW_STACK`, `CONFIG_PRINTK`, and sparsemem options.

## Integration Points

This file exports many small utilities for drivers, filesystems, executable loading, mmap paths, LSMs, folio users, page-debug code, and compatibility code during mmap API conversion. It integrates with `do_mmap()`, userfaultfd unmap completion, memcg/allocator buckets, `/proc/sys/vm` sysctls, `vm_committed_as`, task `arg_*` and `env_*` fields, vmalloc/slab object dumping, and VMA descriptor action helpers used by mapping code.

## Risks

Integer overflow and bounds checking are recurring concerns in allocation and mmap helpers; the file uses overflow checks for vmalloc arrays and offset validation for `vm_mmap()`. User-copy helpers must free the right allocation type on fault. Overcommit policy changes require synchronization of per-CPU counters before switching to strict mode. `get_cmdline()` reads another task's memory and must tolerate mutated argument strings. Compatibility mmap helpers are transitional and can be fragile when stacked drivers mix old `.mmap()` and newer `.mmap_prepare()` behavior.

## Test/Build Signals

Many symbols are exported, so build failures often appear as link or configuration-specific errors. `arch_pick_mmap_layout()` is exported for KUnit when MMU is enabled. Sysctl behavior can be tested through `vm.overcommit_memory`, `vm.overcommit_ratio`, and `vm.overcommit_kbytes`. Runtime signals include warnings from overcommit failure, action dispatch warnings for unsupported NOMMU operations, object provenance output from `mem_dump_obj()`, and error returns from user-copy and mmap helpers. Coverage should include MMU and NOMMU builds, sysctl-enabled and disabled builds, shadow-stack builds, user-copy fault injection, and mmap action success/error hooks.
