# Research: sources/linux/arch/s390/mm/cmm.c

## Purpose
This file implements the s390 cooperative memory management (CMM) interface, allowing the system to balloon memory out by allocating and diagnosing pages, then later release or time out that reserved memory.

## Important APIs/Data Structures
`struct cmm_page_array` chains lists of allocated pages. Key state includes `cmm_pages`, `cmm_timed_pages`, their target values, timeout parameters, the page lists, a worker thread, and a timer. Core helpers are `cmm_alloc_pages()`, `cmm_free_pages()`, `cmm_thread()`, `cmm_set_pages()`, `cmm_add_timed_pages()`, and `cmm_set_timeout()`. Control interfaces are the sysctl handlers and, under `CONFIG_CMM_IUCV`, the SMSG callback `cmm_smsg_target()`.

## Control Flow
At init, the module registers sysctls, optionally registers an IUCV SMSG callback, installs an OOM notifier, and starts `cmmthread`. The thread sleeps until current page counts differ from targets, then allocates or frees one page at a time, using `diag10_range()` to hand allocated pages to the hypervisor-side cooperative management mechanism. Timed pages are decremented by a timer callback, and the OOM notifier opportunistically frees up to 256 pages when memory pressure occurs.

## Dependencies
It depends on sysctl infrastructure, kthreads, timers, OOM notifier APIs, page allocation/freeing, s390 `diag10_range`, and optional IUCV SMSG support from the included driver header.

## Integration Points
This module exposes `/proc/sys/vm/cmm_pages`, `/proc/sys/vm/cmm_timed_pages`, and `/proc/sys/vm/cmm_timeout`, and optionally accepts control messages like `CMM SHRINK`, `CMM RELEASE`, and `CMM REUSE` from an authorized sender. It sits at the boundary between the Linux MM and the s390 hypervisor environment.

## Risks
The implementation deliberately allocates real pages to withdraw memory, so bugs here directly affect system memory pressure. Concurrency between the worker thread, timer, OOM notifier, and SMSG/sysctl control paths must stay coherent. Another risk is command parsing: malformed user or SMSG input should not corrupt target accounting.

## Test/Build Signals
Build inclusion is gated by `CONFIG_CMM`. Runtime signals come from sysctl behavior, correct adjustment of reserved page counts, OOM-driven reclamation, and optional SMSG command handling in CMM-enabled guest environments.
