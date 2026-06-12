# Research: sources/linux/tools/testing/selftests/net/amt.sh

## Purpose
This script tests the Automatic Multicast Tunneling driver. It builds listener, gateway, relay, and source namespaces, creates AMT gateway/relay devices, verifies discovery, forwards IPv4 and IPv6 multicast traffic, and runs large UDP multicast torture sends.

## Important APIs/Data Structures
Key namespace variables are `LISTENER`, `GATEWAY`, `RELAY`, and `SOURCE`. The script uses `ip link add ... type amt`, bridge devices, veth pairs, IPv4/IPv6 multicast addresses, `smcrouted`/`smcroutectl`, `iptables`/`ip6tables`, `socat`, `nc`, `jq`, and helper `wait_local_port_listen` from `lib.sh`.

## Control Flow
The script checks `iproute2` AMT support, creates namespaces, configures underlay and bridge topology, enables forwarding and TTL/hop-limit mangle rules, starts multicast routing in the relay namespace, checks AMT remote discovery via JSON link data, then runs IPv4 and IPv6 forwarding tests with listener processes and delayed senders. Finally it sends repeated 100 MB multicast payloads for stress coverage.

## Dependencies
It requires root, network namespaces, AMT kernel support, iproute2 AMT support, bridge/veth support, smcrouted tools, iptables/ip6tables, socat, netcat, jq, and multicast routing behavior.

## Integration Points
The top-level net Makefile lists it as a test program. It depends on shared `lib.sh` for wait helpers.

## Risks
The test is environment-heavy and can be flaky if tools are absent, multicast routing daemons fail, or timing around listeners is slow. The torture phase moves large data volumes.

## Test/Build Signals
Success prints OK lines for discovery, IPv4/IPv6 forwarding, and torture traffic, then exits zero. Any forwarding check sets `ERR=1`.
