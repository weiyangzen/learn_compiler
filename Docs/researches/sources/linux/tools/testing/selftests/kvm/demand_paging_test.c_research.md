# Research: sources/linux/tools/testing/selftests/kvm/demand_paging_test.c

## Purpose
This performance-oriented selftest measures KVM guest memory demand paging with optional userfaultfd handling. It supports missing faults, minor faults for shared memory, multiple vCPUs, per-vCPU or shared userfaultfd regions, artificial UFFD delay, and alternate backing sources.

## Important APIs/Data Structures
- `struct test_params` stores UFFD mode, single-UFFD choice, delay, readers per UFFD, backing source, and whether vCPU memory accesses are partitioned.
- `memstress_*` helpers create the VM and drive guest memory access.
- `struct uffd_desc` and `uffd_setup_demand_paging()` manage userfaultfd reader threads.
- `guest_data_prototype` is copied into faulted pages for missing faults and prefaulted for minor faults.

## Control Flow
When `__NR_userfaultfd` exists, `main()` parses guest mode, UFFD mode, backing source, memory size, vCPU count, CPU pinning, reader count, and overlap options. `run_test()` creates a memstress VM, chooses demand paging size from backing source page size, optionally prefaults alias memory for minor faults, registers one or more UFFDs, starts vCPU worker threads, joins them, stops UFFD handlers, and prints execution time and paging rates. Each UFFD page request is resolved by `UFFDIO_COPY` for missing faults or `UFFDIO_CONTINUE` for minor faults.

## Dependencies
The file depends on `memstress.h`, `guest_modes.h`, `ucall_common.h`, `userfaultfd_util.h`, Linux `userfaultfd.h`, pthreads, and syscall numbers. Without `__NR_userfaultfd`, it builds a skip-only `main()`.

## Integration Points
The test integrates with KVM through the memstress VM/vCPU harness and with Linux demand paging through userfaultfd registration and ioctls. CPU pinning uses KVM selftest pinning helpers, and backing memory policy comes from the VM memory backing source parser.

## Risks
Minor faults require shared backing; the test fails fast if a non-shared backing source is selected. Multiple readers can race to resolve the same fault, so `EEXIST` from `UFFDIO_COPY`/`UFFDIO_CONTINUE` is treated as benign. Performance numbers are sensitive to backing source, vCPU count, CPU pinning, and artificial delay.

## Test/Build Signals
On systems without `__NR_userfaultfd`, the binary reports `KSFT_SKIP`. Runtime success is completion of all selected guest modes with `UCALL_SYNC` from each vCPU and printed per-vCPU/overall paging rates.
