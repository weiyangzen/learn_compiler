# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/signal_pending.c

## Purpose
This test verifies that long-running `BPF_PROG_TEST_RUN` executions terminate promptly when a signal becomes pending, covering socket filter and flow dissector program types.

## Important APIs/data structures
- `sigalrm_handler()` is an empty SIGALRM handler used only to create a pending/handled signal.
- `test_signal_pending_by_type(enum bpf_prog_type prog_type)` builds an inline 4096-instruction BPF program filled with `r0 = 0` moves and a final exit.
- `LIBBPF_OPTS(bpf_test_run_opts)` uses `pkt_v4`, its size, and `.repeat = 0xffffffff` to request a very long test run.
- Uses `setitimer(ITIMER_REAL)` to deliver SIGALRM after 100 ms.

## Control flow
For each requested program type, the helper builds and loads the synthetic program, installs the SIGALRM handler, arms the timer, and calls `bpf_prog_test_run_opts()` with a huge repeat count. The signal should interrupt the long test-run loop; the test asserts reported duration is at most 500 ms, then restores the default SIGALRM disposition.

## Dependencies
Requires raw BPF instruction macros, `bpf_test_load_program()`, packet fixture `pkt_v4`, interval timers, signal handling, and test-run support for `BPF_PROG_TYPE_SOCKET_FILTER` and `BPF_PROG_TYPE_FLOW_DISSECTOR`.

## Integration points
The test directly exercises kernel test-run interruption behavior. It does not use a skeleton; the BPF program is generated inline in userspace.

## Risks
Duration threshold can be sensitive to very slow or overloaded systems, though it allows 500 ms for a 100 ms timer. Failure before restoring the default signal handler could affect later tests, so cleanup around signal disposition is important.

## Test/build signals
Pass requires program load for both program types, successful timer setup, and `topts.duration <= 500000000` nanoseconds after the signal-interrupted test run.
