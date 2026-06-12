# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pkt_access.c

## Purpose
This test validates packet data access in a SCHED_CLS BPF program for IPv4 and IPv6 test packets.

## Important APIs/data structures
- `test_pkt_access()` loads `./test_pkt_access.bpf.o` as `BPF_PROG_TYPE_SCHED_CLS`.
- Uses `pkt_v4` and `pkt_v6` from `network_helpers.h` as inputs.
- Uses `LIBBPF_OPTS(bpf_test_run_opts)` with high repeat count and `bpf_prog_test_run_opts()`.

## Control flow
The test loads the BPF object, runs it with the IPv4 packet, checks syscall success and zero retval, then swaps input data to the IPv6 packet, resets `data_size_out`, and repeats the same assertions.

## Dependencies
Requires the compiled BPF object, network helper packet fixtures, and kernel support for `BPF_PROG_TEST_RUN` on SCHED_CLS programs.

## Integration points
This is a direct object load test via `bpf_prog_test_load()`. It validates the packet-access BPF program's runtime behavior through the selftest harness.

## Risks
A stale `data_size_out` would affect the second run, so the explicit reset is important. High `repeat` count increases runtime but also exercises JIT/interpreter stability.

## Test/build signals
Pass requires object load, successful IPv4 and IPv6 test runs, and zero BPF return values for both packets.
