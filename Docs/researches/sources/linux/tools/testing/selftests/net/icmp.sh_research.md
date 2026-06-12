# Research: sources/linux/tools/testing/selftests/net/icmp.sh

## Purpose
Tests that IPv4 ICMP unreachable responses generated in a namespace without an IPv4 source address use the dummy address `192.0.0.8` rather than `0.0.0.0`.

## Important APIs/data structures
The script defines address constants for two namespaces, a `cleanup` function, and uses a temporary tcpdump output file. It configures IPv4 routes via IPv6 next hops, causing an ICMP net-unreachable response from `ns2`.

## Control flow
It creates namespaces `NS1` and `NS2`, connects them with a veth pair, assigns IPv4 only on `NS1` and IPv6 on both sides, adds v4-via-v6 routes, enables IPv4 forwarding and disables ICMP rate limiting in `NS2`, starts ping, captures one ICMP response with tcpdump, and checks the source IP.

## Dependencies
The script sources `lib.sh` and requires `ip`, `ping`, `tcpdump`, `awk`, `timeout`, namespace support, and RFC 7600 dummy address behavior in the kernel.

## Integration points
It integrates IPv4 ICMP error generation with IPv6 nexthop routing and namespace isolation.

## Risks
The capture depends on tcpdump output format and timing. If no packet is captured, `RESP_IP` will be empty and the test fails with a source mismatch.

## Test/build signals
The only pass output is `OK`. A wrong response source prints `FAIL - got ICMP response from ...` and exits 1.
