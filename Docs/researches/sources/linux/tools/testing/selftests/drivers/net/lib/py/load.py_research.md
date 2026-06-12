# Research: sources/linux/tools/testing/selftests/drivers/net/lib/py/load.py

## Purpose
This module provides traffic-generation helpers for driver selftests. `Iperf3Runner` runs controlled iperf3 server/client pairs, and `GenerateTraffic` maintains a long-lived multi-stream iperf3 load for tests that need packets in flight.

## Important APIs and Data Structures
`Iperf3Runner` stores the environment, port, optional server/client bind addresses, and constructs server/client commands. `measure_bandwidth()` parses iperf3 JSON and averages the stable middle intervals. `GenerateTraffic` owns background server and client command objects and uses link RX packet counters to wait for traffic ramp-up or a target packet count.

## Control Flow
`GenerateTraffic.__init__()` starts a one-shot local iperf3 server, launches a long-duration remote client with 16 streams, and waits until packet rate exceeds 1000 pps. `wait_pkts_and_stop()` blocks until enough RX packets arrive, then stops both processes. `stop()` terminates the background commands, optionally prints output, and waits for remote TCP sockets to disappear from `/proc/net/tcp*`.

## Dependencies
The module depends on `iperf3` on both local and remote endpoints, `ip -s link` JSON counters, command wrappers, random port allocation, and the remote execution object supplied by the environment.

## Integration Points
`rss_ctx.py` and `pp_alloc_fail.py` use `GenerateTraffic` to produce sustained traffic while sampling queue stats or injecting allocation failures. Other performance-oriented tests can use `Iperf3Runner` directly for bandwidth measurement.

## Risks
Traffic readiness uses RX packet deltas and fixed polling loops, which may be affected by low-speed devices or delayed stats. The TCP cleanup regex depends on `/proc/net/tcp*` formatting and the hex port representation. Long-duration clients must always be terminated to avoid leaking remote traffic.

## Test and Build Signals
Successful construction of `GenerateTraffic` means iperf3 started and traffic ramped up. Failure to ramp up stops the processes and raises an exception. There is no build output; runtime depends on installed iperf3.
