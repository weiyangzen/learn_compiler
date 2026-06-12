# Research: sources/linux/tools/testing/selftests/bpf/cgroup_tcp_skb.h

## Purpose
Provides shared TCP connection state constants for cgroup TCP skb selftests.

## Important APIs/data structures
Defines states from `INIT` and `CLOSED` through SYN, established, FIN, close-wait, last-ack, and time-wait variants. Some states add send-tracking detail such as `SYN_RECV_SENDING_SYN_ACK`, `CLOSE_WAIT_SENDING_ACK`, and `TIME_WAIT_SENDING_ACK`.

## Control flow
Header only; values are consumed by tests.

## Dependencies
No substantial external dependencies beyond includer type context.

## Integration points
Keeps BPF program and user-space expectations aligned while tracking messages sent to and from sockets.

## Risks
Renumbering enum values can break cross-object comparisons.

## Test/build signals
Tests compile and compare expected enum values successfully.
