# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_profiler.c

## Purpose
This test checks that three profiler BPF programs load, attach to their raw tracepoint hooks, and can be sanity-run with synthetic context data.

## Important APIs/data structures
The file uses `profiler1`, `profiler2`, and `profiler3` skeletons plus `progs/profiler.h`. `sanity_run()` supplies a three-element `__u64 args[]` context to `bpf_prog_test_run_opts()` and expects both syscall success and zero BPF retval.

## Control flow
`test_test_profiler()` opens/loads and attaches each profiler skeleton in sequence. After each attach it calls `sanity_run()` on that skeleton's `raw_tracepoint__sched_process_exec` program. Cleanup destroys all skeletons regardless of where execution exits.

## Dependencies
Dependencies include generated profiler skeletons, raw tracepoint support, libbpf test-run APIs, and the shared profiler header.

## Integration points
The file integrates BPF raw tracepoint programs with the selftest skeleton lifecycle and BPF_PROG_TEST_RUN path.

## Risks
The three skeletons are exercised sequentially, so an early failure skips later runtime checks. The test assumes synthetic context shape remains compatible with the profiler programs.

## Test/build signals
Pass requires all three skeletons to open/load/attach and for each test-run to return success with zero `retval`.
