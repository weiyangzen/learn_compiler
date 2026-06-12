# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6_forward_instats_vrf.sh

## Purpose
This selftest verifies that IPv6 input statistics on the incoming router interface are updated correctly when forwarding through a VRF. It checks normal reachability and several error counters.

## Important APIs and Data Structures
Tests are `ipv6_ping`, `ipv6_in_too_big_err`, `ipv6_in_hdr_err`, `ipv6_in_addr_err`, and `ipv6_in_discard`. The topology uses `h1`, router interfaces `rtr1`/`rtr2` in VRF `router`, and `h2`. Counters are read with `ipv6_stats_get $rtr1` for `Ip6InTooBigErrors`, `Ip6InHdrErrors`, `Ip6InAddrErrors`, and `Ip6InDiscards`.

## Control Flow
Setup creates host VRFs, a router VRF, IPv6 addresses/routes, lowers MTU on the egress side, and enables forwarding. The ping test confirms forwarding. The too-big test sends an oversized ping. The header-error test uses traceroute6 to create hop-limit expiry. The address-error test temporarily disables global IPv6 forwarding while sending a packet. The discard test installs an XFRM forward policy that blocks traffic. Each test compares pre/post counters on `rtr1`.

## Dependencies
It sources `lib.sh` and requires `$TROUTE6`, ping6, VRFs, IPv6 forwarding, MTU helpers, XFRM policy support, and IPv6 stats access.

## Integration Points
The file exercises the IPv6 forwarding path, VRF input accounting, MTU/error handling, traceroute-generated hop-limit errors, and XFRM discard accounting.

## Risks
Temporarily changing `net.ipv6.conf.all.forwarding` affects global host state during the test. Counter increments may vary if packets are filtered earlier or traceroute6 behaves differently.

## Test/Build Signals
Passing means incoming-interface IPv6 stats reflect forwarded packet errors in a VRF topology.
