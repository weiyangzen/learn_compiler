# Research: sources/linux/tools/testing/selftests/cgroup/test_memcontrol.c

## Purpose
This large cgroup v2 memory-controller selftest validates memory controller delegation, current and peak accounting, protection (`memory.min`/`memory.low`), high/max limits, proactive reclaim, swap limits and peaks, OOM events and grouped OOM behavior, socket memory accounting, and inotify deletion events.

## Important APIs/Data Structures
Shared helpers include `get_temp_fd()`, `alloc_pagecache()`, `alloc_anon()`, `is_swap_enabled()`, `set_oom_adj_score()`, `cg_test_proc_killed()`, `reclaim_until()`, TCP server/client helpers, and `read_event()`. Globals `has_localevents` and `has_recursiveprot` record memory feature behavior. The test table contains memory-controller cases such as subtree control, current/peak, min/low, high/high_sync/max, reclaim, swap peak, OOM events, socket accounting, OOM group cases, and inotify deletion cases.

## Control Flow
`main()` discovers cgroup v2, checks and enables the memory controller, discovers feature flags, then iterates the test table. Tests create temporary hierarchies, set memory limits and protection knobs, run child allocators or socket workloads in cgroups, read `memory.current`, `memory.stat`, `memory.events`, `memory.peak`, and swap files, then destroy the hierarchy.

## Dependencies
The file depends on cgroup v2 memory controller files, swap availability for swap-specific tests, inotify, IPv6/TCP loopback support, `O_TMPFILE`, mmap/mlock, OOM score controls, and the shared cgroup library.

## Integration Points
It is the main memory cgroup test in this subset and shares utility functions with kmem, hugetlb, and zswap tests through `cgroup_util.h`. It also references behavior modeled by nearby `memcg_protection.m`, though that file is not part of this work item.

## Risks
The test deliberately triggers OOM kills, memory pressure, socket buffer growth, and reclaim. Some checks are timing-sensitive due to asynchronous rstat flushing and process death. Feature differences such as `memory_localevents`, `memory_recursiveprot`, writable peak files, or swap availability cause skips or different expected counters.

## Test/Build Signals
The kselftest plan reports each memory test individually. Skips can indicate missing cgroup v2, missing memory controller, absent swap, older kernels without writable peak files, or unsupported protection files. Failures identify accounting, event propagation, reclaim, limit, or notification regressions.
