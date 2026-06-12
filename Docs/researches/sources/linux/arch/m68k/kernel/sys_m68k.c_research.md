# Research: sources/linux/arch/m68k/kernel/sys_m68k.c

## Purpose
This file contains m68k-specific syscall implementations and syscall wrappers whose ABI or hardware behavior differs from generic Linux, especially around `mmap2`, cache flushing, atomic compare-exchange, page size, and thread area access.

## Important APIs/data structures
Major functions are `sys_mmap2()`, `sys_cacheflush()`, `sys_atomic_cmpxchg_32()`, `sys_getpagesize()`, `sys_get_thread_area()`, `sys_set_thread_area()`, and `sys_atomic_barrier()`. Internally it defines `cache_flush_040()` and `cache_flush_060()` plus `virt_to_phys_040/060` helpers.

## Control flow
`sys_mmap2()` delegates to `ksys_mmap_pgoff()` with an m68k-specific note about Sun-3 page size. `sys_cacheflush()` validates scope/cache arguments, checks permissions for global flushes, verifies VMA coverage for partial flushes, and dispatches to CPU-specific cache operations, with dynamic escalation of line/page/all scope on 040/060. `sys_atomic_cmpxchg_32()` manually walks the page tables under `mmap_read_lock()`, performs a user-memory compare-and-swap if the page is writable/present, and simulates a write fault via `do_page_fault()` when COW or fault handling is needed.

## Dependencies
It depends on MMU page-table helpers, cache-control constants, `do_page_fault()`, current thread-info TLS storage, and generic syscall/MM APIs. Non-MMU builds replace cache flush and atomic compare-exchange with simplified versions.

## Integration points
`syscalltable.S` exposes these entry points in the syscall table. Signal/trap code interacts indirectly via restarted syscalls and page faults. Thread-area helpers pair with ptrace and clone TLS handling in `process.c`.

## Risks
This file manipulates caches and user memory at a very low level. The MMU-specific compare-exchange path is especially subtle because it depends on direct page-table inspection and synthetic fault handling. CPU-specific cache sequences must match real hardware behavior or risk stale instructions/data.

## Test/build signals
Runtime signals are correct `mmap2`, functional `cacheflush`, stable atomic primitives under contention/faults, and correct TLS reads/writes. Build coverage depends on `CONFIG_MMU` and CPU-family options.
