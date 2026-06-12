# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/preempted_bpf_ma_op.c

## Purpose
This test stresses BPF memory allocator operations when multiple BPF programs are repeatedly test-run from threads pinned to the same CPU, targeting preemption and allocation race behavior.

## Important APIs/data structures
- `ALLOC_THREAD_NR` is four worker threads; `ALLOC_LOOP_NR` is 512 iterations per worker.
- `struct alloc_ctx` carries a program fd, a shared no-memory flag pointer, and accumulated run errors.
- `run_alloc_prog()` pins the worker to CPU 0 and repeatedly calls `bpf_prog_test_run_opts()`.
- `test_preempted_bpf_ma_op()` loads/attaches `preempted_bpf_ma_op.skel.h`, finds programs named `test0` through `test3`, and coordinates threads.

## Control flow
The skeleton is opened, loaded, and attached. For each worker slot, the test finds a BPF program by generated name, stores its fd in `alloc_ctx`, and starts a pthread running that program repeatedly. Threads stop early if the BPF-side `nomem_err` flag becomes true. After joining, the harness asserts that no thread accumulated syscall or BPF retval errors.

## Dependencies
Requires pthreads, CPU affinity support, generated `preempted_bpf_ma_op` skeleton, and kernel support for the BPF memory allocator paths exercised by the BPF programs.

## Integration points
The test depends on exact BPF program names (`test0`...`test3`) and a skeleton BSS flag that reports allocation exhaustion. It uses `bpf_prog_test_run_opts()` rather than packet input.

## Risks
Pinning all threads to CPU 0 can fail or behave differently under cpuset restrictions. Allocation-pressure behavior can depend on kernel memory limits; the no-memory flag avoids endless loops but can reduce stress coverage.

## Test/build signals
Pass requires skeleton load/attach, all named programs found, thread creation/join success, and each `ctx[i].run_err` remaining zero.
