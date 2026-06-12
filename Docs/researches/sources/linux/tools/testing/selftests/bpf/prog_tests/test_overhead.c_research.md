# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_overhead.c

## Purpose
This file is a microbenchmark-style selftest that compares task rename throughput with no BPF program and with kprobe, kretprobe, raw tracepoint, fentry, and fexit hooks attached.

## Important APIs/data structures
It opens `test_overhead.bpf.o` directly with libbpf, finds programs `prog1` through `prog5`, uses `bpf_program__attach_kprobe()`, `bpf_program__attach_raw_tracepoint()`, and `bpf_program__attach_trace()`, and repeatedly writes to `/proc/self/comm` in `test_task_rename()`.

## Control flow
`test_test_overhead()` saves the original process comm, opens and loads the object, pins the process to CPU 0, performs a baseline rename loop, then attaches one hook type at a time, runs the loop, prints events-per-second, and destroys each link before the next attach. Cleanup restores the original comm and closes the object.

## Dependencies
Dependencies include `test_overhead.bpf.o`, kernel support for each attach type, access to `/proc/self/comm`, `sched_setaffinity`, and `prctl`.

## Integration points
The test integrates selftest output reporting with BPF attach APIs and the `__set_task_comm`/`task_rename` kernel event path.

## Risks
This is performance-sensitive and prints rates rather than asserting thresholds. Attach support can vary by kernel configuration, and CPU affinity failures are not asserted.

## Test/build signals
Build/runtime success requires finding all five programs and loading the object. The main observable signal is successful attach/detach and printed `task_rename` rate lines.
