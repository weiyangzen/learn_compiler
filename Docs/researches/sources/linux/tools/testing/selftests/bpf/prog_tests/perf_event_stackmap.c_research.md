# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/perf_event_stackmap.c

## Purpose
This test validates BPF stack collection from a perf event. It attaches a perf-event BPF program to a CPU cycles PMU event and verifies that kernel/user stack IDs and copied stack data are recorded by the BPF program.

## Important APIs/data structures
- `func_1()` through `func_6()` form a noinline user call chain used to generate user stack frames.
- `test_perf_event_stackmap()` configures `struct perf_event_attr` with hardware CPU cycles, callchain, and branch-stack sampling.
- Uses `perf_event_stackmap.skel.h`, `perf_event_open`, `bpf_program__attach_perf_event()`, and skeleton data fields `stackid_kernel`, `stackid_user`, `stack_kernel`, and `stack_user`.

## Control flow
The test opens and loads the skeleton, pins the current thread to CPU 0, opens a CPU-scoped perf event, attaches the BPF program to that event, and calls `func_6()` to create repeated nested call stacks. It then checks that all four stack-result fields equal `2`, indicating the BPF program observed expected stack-map/get-stack success markers.

## Dependencies
It requires PMU support for `PERF_COUNT_HW_CPU_CYCLES`, branch/callchain sampling support, CPU 0 availability, pthread affinity support, and the generated skeleton. `read_perf_max_sample_freq()` comes from the selftest helpers.

## Integration points
The skeleton's `oncpu` program must be attachable to a perf event, and its `.data` section is the user-space contract for success flags. The test participates in the generic test runner through `test_perf_event_stackmap()`.

## Risks
Hardware PMU availability varies across virtualized or restricted systems; the test skips if `perf_event_open` fails. Pinning only to CPU 0 can fail on unusual cpuset restrictions. The expected marker value `2` is a tight contract with the BPF program.

## Test/build signals
Successful build needs `perf_event_stackmap.skel.h`. Runtime pass requires skeleton load, perf event open, perf-event attach, and all four stack fields set to `2`; unsupported CPU events call `test__skip()`.
