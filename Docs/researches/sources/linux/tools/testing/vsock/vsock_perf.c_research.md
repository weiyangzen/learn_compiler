# Research: sources/linux/tools/testing/vsock/vsock_perf.c

## Purpose
This file implements `vsock_perf`, a sender/receiver benchmark for AF_VSOCK stream throughput. It measures bytes transferred, Gbit/s, time spent in reads or sends, poll wakeups, and optional `MSG_ZEROCOPY` behavior.

## Important APIs/Data Structures
Important helpers include `memparse()`, `vsock_increase_buf_size()`, local `vsock_connect()`, `get_gbps()`, `run_receiver()`, `enable_so_zerocopy()`, `run_sender()`, and `strtolx()`. Global settings cover port, buffer size, vsock buffer size, and zerocopy mode.

## Control Flow
`main()` parses mode and sizing options. Receiver mode binds/listens, accepts one stream, tunes buffers and `SO_RCVLOWAT`, then polls and reads until EOF. Sender mode connects, allocates or mmaps a transmit buffer, repeatedly sends until the byte target is reached, and reads zerocopy completions when enabled.

## Dependencies
The benchmark depends on Linux vsock stream sockets, socket buffer options, poll, mmap, realtime clock, and `vsock_recv_completion()` from `msg_zerocopy_common.c` for zerocopy mode.

## Integration Points
Built by the vsock Makefile as `vsock_perf`. It is not part of the synchronized `run_tests()` harness and is run manually as one receiver plus one sender using a target CID and shared port.

## Risks
Benchmark numbers are sensitive to buffer sizes, transport implementation, scheduler load, and clock choice. Zerocopy mode expects error-queue completions after each send and may block or fail if the transport lacks support. `memparse()` accepts suffixes through fall-through shifts and does limited validation.

## Test/Build Signals
Successful runs print total bytes and throughput for sender or receiver. Build success only requires the common zerocopy object; no pthread or liburing dependency is needed for this binary.
