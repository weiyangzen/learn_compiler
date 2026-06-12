# Research: sources/linux/tools/testing/selftests/net/udpgso_bench_tx.c

## Purpose
`udpgso_bench_tx.c` is the transmitter side of UDP/TCP GSO benchmarks. It can send plain UDP, UDP segmented with `UDP_SEGMENT`, UDP via `sendmmsg`, TCP streams, zerocopy sends, and transmit timestamped sends while reporting throughput or audit counts.

## Important APIs/Data Structures
Global `cfg_*` variables control protocol, address family, payload length, port, runtime, CPU affinity, connected vs connectionless UDP, GSO size, zerocopy, timestamping, polling, sendmmsg, and audit mode. Important APIs include `send`, `sendto`, `sendmsg`, `sendmmsg`, `SO_ZEROCOPY`, `MSG_ZEROCOPY`, `SO_TIMESTAMPING`, `MSG_ERRQUEUE`, `UDP_SEGMENT`, `poll`, and `sched_setaffinity`.

## Control Flow
`main` parses options, initializes patterned buffers, opens a TCP or UDP socket, enables optional zerocopy/timestamping/PMTU behavior, connects if requested, then loops until message count, runtime, or SIGINT termination. It dispatches each iteration to `send_tcp`, `send_udp`, `send_udp_sendmmsg`, or `send_udp_segment`. Error queue flushing collects timestamp and zerocopy completions. Periodic reports print throughput; audit mode verifies that timestamp and zerocopy completion counts match sent calls.

## Dependencies
Requires Linux UDP segmentation, optional zerocopy and timestamping kernel support, destination listener from the harness, and standard networking headers. Unsupported zerocopy exits with kselftest skip.

## Integration Points
Used by multiple selftests/net shell scripts as the traffic generator for UDP GSO, UDP GRO, forwarding, veth, and benchmark scenarios. It pairs closely with `udpgso_bench_rx.c`.

## Risks
Audit mode is strict about completion counts and can fail if error queue events are delayed. `cfg_payload_len` must fit `ETH_MAX_MTU - hdrlen`. Segment offload cannot be combined with sendmmsg. Hardware timestamping depends on device support and may report timestamp errors.

## Test/Build Signals
Benchmark mode prints per-second TX rates. Audit mode prints a summary and exits nonzero on mismatched timestamp or zerocopy counts. Unsupported zerocopy prints a message and exits `KSFT_SKIP`.
