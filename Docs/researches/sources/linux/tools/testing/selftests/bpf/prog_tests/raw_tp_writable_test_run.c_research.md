# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_test_run.c

## Purpose
This serialized test verifies writable raw tracepoint side effects during `BPF_PROG_TEST_RUN`, specifically that a writable tracepoint can modify the test-run return path while attached and no longer does after detach.

## Important APIs/data structures
- `trace_program[]` is a raw instruction program that writes `42` into the writable tracepoint context.
- `skb_program[]` is a trivial socket filter returning zero.
- Uses `bpf_raw_tracepoint_open("bpf_test_finish", ...)` and `bpf_prog_test_run_opts()` on the socket filter.

## Control flow
The test loads the writable raw tracepoint program, loads a socket filter, attaches the writable program to `bpf_test_finish`, then runs the socket filter with dummy data. While attached, the tracepoint modification should make the test-run syscall return `42` while the socket filter retval remains zero. After closing the tracepoint fd, a second test run should return normal syscall success and zero BPF retval.

## Dependencies
Requires raw writable tracepoint support, the internal `bpf_test_finish` tracepoint, socket-filter test-run support, and raw BPF instruction loading.

## Integration points
This test couples the generic BPF test-run path with a writable raw tracepoint hook that observes/modifies completion metadata. It is serialized because the tracepoint can affect other tests.

## Risks
The comment notes conflicts with other tests; concurrent `BPF_PROG_TEST_RUN` users could be affected while the tracepoint is attached. The expected syscall return value is intentionally unusual and tied to kernel internals.

## Test/build signals
Pass requires both programs to load, raw tracepoint attach success, first socket-filter test run returning syscall value `42` and retval zero, then normal syscall success and retval zero after detach.
