# Research: sources/linux/tools/testing/selftests/net/txtimestamp.c

## Purpose
`txtimestamp.c` exercises Linux transmit timestamping for TCP, UDP, raw sockets, and PF_PACKET over IPv4 and IPv6. It validates SCHED/ENQ, SND, and ACK timestamp delivery, timestamp keys, optional payload delivery, pktinfo, poll/epoll wakeups, and timing tolerances.

## Important APIs/Data Structures
Important options are carried in global `cfg_*` variables. `struct timing_event` accumulates timestamp latency statistics. Core APIs include `SO_TIMESTAMPING`, `SCM_TIMESTAMPING`, `SCM_TS_OPT_ID`, `MSG_ERRQUEUE`, `sock_extended_err`, `scm_timestamping`, `SOF_TIMESTAMPING_TX_*`, `IP_PKTINFO`, `IPV6_PKTINFO`, `poll`, and `epoll`. Raw/PF_PACKET modes build IPv4/IPv6/UDP headers directly.

## Control Flow
`main` parses options, resolves the destination hostname, optionally creates listening sockets, and calls `do_main` for IPv4 and/or IPv6. `do_main` runs `do_test` for SND, ENQ, ENQ+SND, and TCP ACK combinations. `do_test` creates the socket, configures timestamping, sends `cfg_num_pkts` messages, records user-space send time, waits through poll/epoll unless busy-polling, and drains the error queue with `recv_errmsg`. Control-message parsing pairs timestamp and extended-error cmsgs, validates keys/timing, prints details, and records aggregate timing stats.

## Dependencies
Requires Linux timestamping UAPI support, socket error queues, protocol support for selected modes, a reachable/listening destination, and root/capability for raw or PF_PACKET modes. `KSFT_MACHINE_SLOW` can relax timestamp timing failures.

## Integration Points
`txtimestamp.sh` is the shell harness that configures loopback netem/ifb delay and invokes this binary across protocol and option combinations. The C program can also be used standalone for targeted timestamp debugging.

## Risks
Timestamp validation is inherently timing-sensitive. The program assumes timestamp key progression semantics that differ for TCP and datagram sockets and disables TCP `SCM_TS_OPT_ID`. Raw checksum/header construction is manual. The `-E` option intentionally falls through to `-F`, making edge-triggered epoll wait indefinitely.

## Test/Build Signals
Exit code is `test_failed`. Normal output includes protocol, payload, server port, per-family test labels, timestamp lines, and timing summaries. Build requires headers exposing timestamping constants and packet socket structures.
