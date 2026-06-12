# Research: sources/linux/tools/testing/selftests/cgroup/test_kmem.c

## Purpose
This test binary validates kernel-memory and percpu accounting in the cgroup v2 memory controller. It stresses slab allocations, deleted memory cgroups, `/proc/kpagecgroup`, kernel stack accounting, dying descendants, and percpu metadata accounting.

## Important APIs/Data Structures
Key helpers include `alloc_dcache()`, `alloc_kmem_smp()`, `cg_run_in_subcgroups()`, `spawn_1000_threads()`, and constants `MAX_VMSTAT_ERROR` and `KMEM_DEAD_WAIT_RETRIES`. The test table is `struct kmem_test tests[]`.

## Control Flow
`main()` finds cgroup v2, verifies and enables the memory controller, then runs six tests. Workloads allocate negative dentries through repeated `stat()` calls, create many sub-cgroups, spawn many threads, read cgroup memory counters, poll `nr_dying_descendants`, and compare `memory.current` to detailed `memory.stat` components.

## Dependencies
It depends on cgroup v2 memory files, pthreads, `/proc/kpagecgroup`, `get_nprocs()`, and the shared cgroup utility library. Some accounting comparisons rely on kernel rstat and percpu batching behavior.

## Integration Points
It complements `test_memcontrol.c` by focusing on kernel-side memory charges rather than user anonymous/page-cache limits. It uses the same kselftest and cgroup utility conventions as the rest of the cgroup suite.

## Risks
The tests create many threads and up to 1000 cgroups, which can be heavy on small systems. Accounting tolerances depend on CPU count. RCU freeing and dying-cgroup reclamation are asynchronous, so polling windows matter.

## Test/Build Signals
The plan has six cases. Skips are uncommon after memory controller setup; failures report mismatched memory stats, unreclaimed slab, unreadable `/proc/kpagecgroup`, insufficient kernel-stack accounting, or lingering dying descendants.
