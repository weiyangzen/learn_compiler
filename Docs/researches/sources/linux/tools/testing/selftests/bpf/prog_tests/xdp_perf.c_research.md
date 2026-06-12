# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_perf.c

## Purpose
Provides a simple high-repeat XDP test-run smoke/performance path using `xdp_dummy.bpf.o`. It does not record timing, but it heavily exercises the kernel XDP test-run repeat loop.

## Important APIs/Data Structures
Uses `bpf_prog_test_load`, `bpf_prog_test_run_opts`, `BPF_PROG_TYPE_XDP`, 128-byte input/output buffers, and `repeat = 1000000` in `bpf_test_run_opts`.

## Control Flow
`test_xdp_perf()` loads the dummy XDP object, test-runs it one million times on a fixed buffer, asserts success, `XDP_PASS`, and unchanged output length, then closes the object.

## Dependencies
Depends on `test_progs.h`, the compiled `xdp_dummy.bpf.o` object in the selftest working directory, and kernel support for XDP program test-run with large repeat counts.

## Integration Points
Integrates BPF_PROG_TEST_RUN repeat mode with a minimal XDP pass program. It is a focused harness for the test-run API rather than a full packet-processing correctness test.

## Risks
Large repeat count can expose performance or timeout issues in slow environments. It does not validate packet content or emit benchmark timing, so diagnostics are limited to load/run/retval/length signals.

## Test/Build Signals
Success is a loadable dummy XDP object, zero test-run error after one million repeats, `XDP_PASS`, and `data_size_out == 128`.
