# Research: sources/linux/tools/testing/selftests/cgroup/test_zswap.c

## Purpose
This selftest validates zswap behavior under the cgroup v2 memory controller. It checks zswap usage, disabling zswap per cgroup, zswap-in accounting, writeback enabled/disabled behavior, per-memcg writeback isolation, kmem charge attribution, and incompressible-page accounting.

## Important APIs/Data Structures
Important helpers include `read_int()`, `set_min_free_kb()`, `get_zswap_stored_pages()`, `get_cg_wb_count()`, `get_zswpout()`, `allocate_bytes()`, `allocate_and_read_bytes()`, `setup_test_group_1M()`, `attempt_writeback()`, `no_kmem_bypass_child()`, and `allocate_random_and_wait()`. Shared-memory argument structs coordinate child state for kmem-bypass and incompressible tests.

## Control Flow
`main()` finds cgroup v2, verifies zswap is configured, enables memory, and runs eight tests. Tests create limited memory cgroups, allocate memory to force swap/zswap, read `memory.stat` zswap counters and `memory.zswap.*` files, adjust `memory.reclaim`, optionally change `/proc/sys/vm/min_free_kbytes`, and clean up child processes and cgroups.

## Dependencies
The test depends on zswap support at `/sys/module/zswap`, debugfs zswap `stored_pages`, cgroup v2 memory and zswap files, swap/reclaim behavior, `MADV_PAGEOUT`, `/dev/urandom`, and permission to change `min_free_kbytes`.

## Integration Points
It builds on memory controller helpers and complements `test_memcontrol.c` with compressed swap-specific coverage. It uses kselftest reporting and cgroup utility functions for process placement and file I/O.

## Risks
Several tests are environment-sensitive: total RAM above 5 GB skips one case, debugfs or zswap counters may be unavailable, and changing `min_free_kbytes` is global. Memory pressure and reclaim outcomes can vary with host configuration.

## Test/Build Signals
The plan has eight zswap cases. Startup skips without cgroup v2, zswap, or memory controller. Individual failures indicate incorrect zswap counters, writeback policy, cgroup isolation, charge attribution, or incompressible tracking.
