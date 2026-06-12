# Research: sources/linux/tools/testing/selftests/kvm/access_tracking_perf_test.c

## Purpose
`access_tracking_perf_test.c` measures performance effects of KVM access tracking. It repeatedly populates guest memory, marks it idle through page-idle or MGLRU aging mechanisms, and times read/write passes by vCPU threads touching guest pages.

## Important APIs/data structures
Global synchronization uses `iteration`, `iteration_work`, and `vcpu_last_completed_iteration[]`. `struct test_params` carries backing source, per-vCPU memory size, and vCPU count. Page-idle helpers include `lookup_pfn()`, `is_page_idle()`, `mark_page_idle()`, and `pageidle_mark_vcpu_memory_idle()`. MGLRU helpers include `find_generation()` and `lru_gen_mark_memory_idle()`. Runtime orchestration is in `vcpu_thread_main()`, `access_memory()`, `mark_memory_idle()`, `run_test()`, and `main()`.

## Control flow
`main()` parses guest mode, memory size, vCPU count, overlap, backing source, and idle-page warning options. It chooses MGLRU if `lru_gen_usable()` succeeds, creating/running in a memory cgroup, otherwise it verifies `/sys/kernel/mm/page_idle/bitmap`. `run_test()` creates a memstress VM, starts vCPU worker threads, populates memory, runs control write/read passes, marks memory idle, and measures write/read passes over idle memory. Worker threads either run the vCPU to touch memory or mark their assigned pages idle depending on the current iteration.

## Dependencies
The file depends on KVM selftest libraries `kvm_util`, `test_util`, `memstress`, `guest_modes`, `processor`, `ucall_common`, `cgroup_util`, and `lru_gen_util`. Runtime dependencies include `/proc/self/pagemap`, `/sys/kernel/mm/page_idle/bitmap`, optional memory cgroup support, optional MGLRU debugfs support, CAP_SYS_ADMIN for PFN lookup, pthreads, and enough guest memory to make TLB/pagevec artifacts small.

## Integration points
`Makefile.kvm` builds this test for x86, arm64, and riscv. It integrates with `for_each_guest_mode()` and memstress guest code rather than defining guest code locally. The cgroup path `access_tracking_perf_test` isolates MGLRU accounting for the test.

## Risks
The test is performance-oriented and intentionally not a deterministic correctness test. Nested virtualization, NUMA balancing, pagevec timing, swapped pages, huge guest pages, or missing CAP_SYS_ADMIN can make idle-page accounting unreliable. The busy-wait iteration protocol assumes vCPU threads make forward progress. Cgroup creation can collide with a pre-existing cgroup of the same name.

## Test/build signals
Build success requires libkvm, memstress, cgroup, and lru_gen helpers. Runtime emits timing lines such as "Populating memory", "Writing to idle memory", and "Reading from idle memory". It skips or warns when aging mechanisms or idle-page reliability prerequisites are not available.
