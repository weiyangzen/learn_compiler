# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/repair.c

## Purpose

`lib/repair.c` provides simplified TCP repair checkpoint and restore helpers for established TCP-AO sockets. It supports tests that verify AO-enabled connections can preserve sequence state, queues, window state, options, and TCP-AO repair state across socket reconstruction.

## Important APIs and Data Structures

Public APIs are `__test_sock_checkpoint`, `test_ao_checkpoint`, `__test_sock_restore`, `test_ao_restore`, `test_sock_state_free`, `test_enable_repair`, `test_disable_repair`, and `test_kill_sk`. Internal helpers include `test_sock_checkpoint_queue`, `test_sock_restore_seq`, and `test_sock_restore_queue`.

The key data structure is `struct tcp_sock_state` from `aolib.h`, containing `struct tcp_info`, `struct tcp_repair_window`, send/receive queue sequence buffers, queue lengths, MSS, and timestamp state. AO-specific state is stored in `struct tcp_ao_repair` supplied by the kernel UAPI.

## Control Flow

Checkpointing reads `TCP_INFO`, local address, `TCP_REPAIR_WINDOW`, output/input queue sizes, queue sequence numbers and queued bytes, `TCP_MAXSEG`, and `TCP_TIMESTAMP`. AO checkpointing reads `TCP_AO_REPAIR`. Restore binds a new socket, makes it nonblocking, restores queue sequence numbers, optionally binds to a device, connects in repair mode, restores negotiated TCP options, replays queued data into send/receive queues, restores the repair window, and finally restores AO repair state when requested.

## Dependencies

The file depends on TCP repair socket options (`TCP_REPAIR`, `TCP_REPAIR_QUEUE`, `TCP_QUEUE_SEQ`, `TCP_REPAIR_WINDOW`, `TCP_REPAIR_OPTIONS`), queue ioctls (`SIOCOUTQ`, `SIOCOUTQNSD`, `SIOCINQ`), TCP-AO repair UAPI, socket binding/connect behavior in repair mode, and helper logging from `aolib.h`.

## Integration Points

It is the TCP repair substrate for the TCP-AO restore tests built by the Makefile. It connects generic TCP repair state with AO-specific repair get/set operations.

## Risks

The implementation is intentionally simplified and only targets established sockets. Queue replay can require chunk-size fallback, and incorrect sequence/window restoration can produce subtle data corruption or stalled sockets. TCP option constants are locally defined when missing, so UAPI drift must be watched.

## Test and Build Signals

Build success requires Linux TCP repair headers and `sockios.h`. Runtime signals are successful checkpoint/restore socket options, no queue length mismatches, successful AO repair get/set, and restored connections that continue passing the higher-level TCP-AO data verification tests.
