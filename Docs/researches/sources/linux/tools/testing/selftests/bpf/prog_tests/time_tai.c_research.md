# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/time_tai.c

## Purpose
This file validates that a BPF program can read TAI time and return sane timestamp values through a test-run skb context.

## Important APIs/data structures
The main entry point is `test_time_tai()`. `ts_to_ns()` converts `struct timespec` to nanoseconds. The test uses `struct __sk_buff` fields `tstamp` and `cb[]` as output channels, `LIBBPF_OPTS(bpf_test_run_opts, ...)`, `bpf_prog_test_run_opts()`, and the generated `test_time_tai.skel.h` skeleton.

## Control flow
The test builds an skb context around `pkt_v4`, opens and loads the skeleton, runs `time_tai`, then reads two timestamps: one from `skb.tstamp` and one reconstructed from `skb.cb[0]` and `skb.cb[1]`. It asserts both are nonzero, monotonic relative to each other, earlier than current `CLOCK_TAI`, and within `TAI_THRESHOLD` of the userspace clock read.

## Dependencies
The file depends on `test_progs.h`, `network_helpers.h`, `test_time_tai.skel.h`, standard time headers, packet data `pkt_v4`, and kernel support for `CLOCK_TAI` plus the BPF helper exercised by the skeleton.

## Integration points
It integrates with the BPF selftest runner through `test_time_tai()` and with the generated BPF program through the skeleton's `progs.time_tai` handle.

## Risks
The one-second threshold assumes test execution and scheduling latency stay low. Clock or helper bugs can appear as nonzero, ordering, future, or range assertion failures. The test also assumes the BPF program encodes the second timestamp exactly as low/high 32-bit values in `cb[]`.

## Test/build signals
Build requires the generated skeleton. A passing test has successful program load/test-run and all TAI assertions satisfied; failures usually point to clock-helper behavior, skb context output handling, or excessive runtime delay.
