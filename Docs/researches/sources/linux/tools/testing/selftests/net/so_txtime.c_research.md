# Research: sources/linux/tools/testing/selftests/net/so_txtime.c

## Purpose
`so_txtime.c` tests the `SO_TXTIME` socket option and `SCM_TXTIME` control messages by sending timed UDP packets between two namespaces or hosts and verifying receive timing and transmit error-queue reporting.

## Important APIs and Data Structures
Global configuration includes `cfg_clockid`, `cfg_port`, `cfg_variance_us`, `cfg_start_time_ns`, `cfg_mark`, `cfg_rx`, `cfg_buf`, `cfg_num_pkt`, `cfg_errq_level`, and `cfg_errq_type`. `struct timed_send` encodes a one-byte payload plus delivery delay. Core helpers include `setsockopt_txtime`, `do_send_one`, `do_recv_one`, `do_recv_errqueue_timeout`, `recv_errqueue_msgs`, `setup_tx`, `setup_rx`, `parse_io`, and `parse_opts`.

## Control Flow
The program parses IPv4/IPv6, clock, source/destination addresses, optional receiver mode, common start time, socket mark, and a comma-delimited payload/delay stream. Transmit mode creates a UDP socket, connects it, enables `SO_TXTIME` with error reporting, waits for the common start time, sends each byte with optional `SCM_TXTIME`, and reads TXTIME errors from the error queue until deadlines pass. Receive mode binds a UDP socket, waits for the same start time, receives each expected byte, compares arrival time against expected delay within variance, and verifies no extra packet remains.

## Dependencies
It depends on Linux `SO_TXTIME`, `SCM_TXTIME`, `sock_txtime`, `SO_EE_ORIGIN_TXTIME`, IPv4/IPv6 UDP, error queues (`IP_RECVERR` or `IPV6_RECVERR`), clock IDs `CLOCK_TAI` and `CLOCK_MONOTONIC`, and qdisc support configured by `so_txtime.sh`.

## Integration Points
`so_txtime.sh` runs this binary as paired sender and receiver in two namespaces, first with `fq` and then optionally with `etf`. The binary also supports standalone sender/receiver use across connected hosts.

## Risks
Timing checks are sensitive to slow machines, scheduler latency, clock availability, qdisc behavior, and namespace setup. `parse_io` supports only eight packets. Error-queue validation assumes TXTIME-specific errno/code combinations and exact ancillary type selection for the address family.

## Test/Build Signals
Transmit mode logs TXTIME drops from the error queue. Receive mode logs each payload, observed delay, and expected delay. Any timing deviation beyond variance exits failure unless `KSFT_MACHINE_SLOW` is set for timing tolerance in the receive path.
