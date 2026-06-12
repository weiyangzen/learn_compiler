# Research: sources/linux/tools/testing/selftests/net/udpgso.c

## Purpose
`udpgso.c` is a UDP segmentation offload regression test. It sends datagrams with and without `UDP_SEGMENT` over IPv4 and IPv6, then verifies expected send failures, segmentation counts, final datagram sizes, connected vs connectionless behavior, `MSG_MORE`, socket-option mode, and IPv6 extension-header handling.

## Important APIs/Data Structures
The core data model is `struct testcase`, with transmit length, expected failure, GSO length, expected full-MSS receive count, last datagram length, and IPv6 extension-header flag. `testcases_v4` and `testcases_v6` enumerate boundary cases around MTU, `ETH_MAX_MTU`, and `UDP_MAX_SEGMENTS`. Key APIs are `sendmsg`, `recv`, `SOL_UDP/UDP_SEGMENT`, `IP_MTU_DISCOVER`, `IPV6_MTU_DISCOVER`, `IPV6_HOPOPTS`, and `getsockopt(IP_MTU/IPV6_MTU)`.

## Control Flow
`main` parses flags and runs IPv4 and/or IPv6 tests. `run_test` creates receiver and transmitter UDP sockets, disables fragmentation through PMTU discovery, and runs connectionless and/or connected cases. `run_all` iterates the chosen testcase table, optionally filtering by test id. `run_one` configures per-test socket state, sends with cmsg or setsockopt `UDP_SEGMENT`, checks whether the send succeeded or failed as expected, and drains receiver datagrams to verify segment sizes and absence of extras.

## Dependencies
Requires kernel UDP GSO support, local routes/MTU prepared by a wrapper such as `udpgso.sh`, IPv4/IPv6 support, and Linux headers defining relevant constants or fallback defines in this file.

## Integration Points
`udpgso.sh` invokes this binary across namespace setups and offload combinations. Other shell harnesses use related benchmark binaries for performance and GRO tests.

## Risks
The testcase matrix relies on exact MTU constants and local route MTU being 1500. Receive verification can hang without the configured receive timeout if wrapper setup is wrong. The send-failure path treats `EMSGSIZE`, `ENOMEM`, and `EINVAL` as expected failure classes, which can mask implementation-specific failure reasons.

## Test/Build Signals
On success it prints each testcase line and final `OK`. Fatal mismatches terminate with `error(1, ...)`. Build requires standard Linux networking headers but has fallback definitions for some UDP constants.
