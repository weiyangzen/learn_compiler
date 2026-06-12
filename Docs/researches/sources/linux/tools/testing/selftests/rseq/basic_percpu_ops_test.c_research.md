# Research: sources/linux/tools/testing/selftests/rseq/basic_percpu_ops_test.c

## Purpose
This test provides basic multithreaded validation of rseq per-CPU operations. It covers a per-CPU spinlock and a per-CPU linked list, using either CPU IDs or memory-map concurrency IDs depending on the build option.

## Important APIs/Data Structures
`RSEQ_PERCPU` resolves to `RSEQ_PERCPU_CPU_ID` or `RSEQ_PERCPU_MM_CID`. `get_current_cpu_id()`, `rseq_validate_cpu_id()`, and `rseq_use_cpu_index()` abstract the chosen index source. Key data structures are `struct percpu_lock`, `struct spinlock_test_data`, `struct percpu_list`, and `struct percpu_list_node`, all padded/aligned per CPU to reduce false sharing. The rseq primitives used are `rseq_cmpeqv_storev()` and `rseq_cmpnev_storeoffp_load()`.

## Control Flow
`main()` registers the current thread, validates CPU/MM-CID availability, runs `test_percpu_spinlock()`, runs `test_percpu_list()`, and unregisters. The spinlock test launches 200 threads, each registering rseq, acquiring the current CPU's lock, incrementing a sharded count, and releasing. The list test initializes per-CPU lists, launches 200 threads that repeatedly pop and push nodes on the current CPU list, then drains all lists and verifies the data sum.

## Dependencies
The file depends on pthreads, scheduler affinity APIs, `kselftest.h`, and `rseq.h`. It requires the local rseq library registration functions and architecture-specific rseq primitive implementations selected by `rseq.h`.

## Integration Points
The Makefile builds this source twice: once as `basic_percpu_ops_test` and once with `BUILDOPT_RSEQ_PERCPU_MM_CID` as `basic_percpu_ops_mm_cid_test`. It is a compact consumer of the same primitives stress-tested more broadly by `param_test.c`.

## Risks
The tests use `CPU_SETSIZE` arrays and assume CPU/MM-CID values fit that range. Affinity changes by external actors can invalidate the final list sum. Heavy thread counts may be noisy on constrained systems.

## Test/Build Signals
Success is a zero exit status after the `spinlock` and `percpu_list` phases. Assertion failures indicate lost updates, corrupted list contents, unavailable CPU/MM-CID state, or rseq registration errors.
