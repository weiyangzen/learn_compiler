# Research: sources/linux/fs/proc/task_mmu.c

## Purpose
Provides MMU-backed `/proc/<pid>` memory files: `maps`, `smaps`, `smaps_rollup`, `clear_refs`, `pagemap`, pagemap scan ioctl support, `numa_maps`, and shared task memory summary helpers.

## Important APIs/data structures
Exported file operation tables include `proc_pid_maps_operations`, `proc_pid_smaps_operations`, `proc_pid_smaps_rollup_operations`, `proc_clear_refs_operations`, `proc_pagemap_operations`, and `proc_pid_numa_maps_operations`. Shared helpers include `task_mem()`, `task_vsize()`, and `task_statm()`. Important private structures include `struct proc_maps_private`, `struct mem_size_stats`, `struct pagemapread`, `struct pagemap_scan_private`, and `struct numa_maps`.

## Control flow
Map readers open by passing ptrace read checks through `proc_mem_open()`, then iterate VMAs under mmap locking or per-VMA locks. `maps` formats VMA ranges and names; `smaps` walks page tables for per-VMA RSS/PSS/swap/flags; `smaps_rollup` accumulates all VMAs while periodically dropping a contended mmap lock. `clear_refs` parses a numeric mode and clears referenced, soft-dirty, or high-water RSS state. `pagemap` reads aligned 64-bit page entries and optionally hides PFNs without `CAP_SYS_ADMIN`; its ioctl can scan ranges and optionally apply userfaultfd write-protection.

## Dependencies
Depends on page-table walking, folio mapcount helpers, hugetlb, THP, KSM, shmem, swap, mempolicy/NUMA, ptrace access control, userfaultfd markers, mmu notifiers, TLB flushing, build-id parsing, and procfs.

## Integration points
PID directory definitions in `base.c` use these operation tables for process memory files. `internal.h` exposes shared state, and proc status/statm code calls the task memory summary helpers.

## Risks
These interfaces are security- and performance-sensitive. PFN disclosure is capability-gated. Page walks must handle concurrent VMA changes, huge pages, migration/device-private entries, and mmap lock contention. Soft-dirty and userfaultfd write-protect changes require correct notifier/TLB ordering.

## Test/build signals
Build matrix should include `CONFIG_PROC_PAGE_MONITOR`, `CONFIG_NUMA`, `CONFIG_PER_VMA_LOCK`, THP, hugetlb, shmem, soft-dirty, pkeys, and userfaultfd. Runtime signals include stable `/proc/<pid>/maps` under VMA churn, accurate smaps/rollup totals, `clear_refs` modes 1-5, aligned pagemap read behavior, PFN hiding without privilege, and pagemap scan ioctl range output.
