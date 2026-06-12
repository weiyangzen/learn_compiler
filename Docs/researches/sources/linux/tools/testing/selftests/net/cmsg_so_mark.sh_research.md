# Research: sources/linux/tools/testing/selftests/net/cmsg_so_mark.sh

## Purpose
`cmsg_so_mark.sh` verifies that `SO_MARK` supplied either by setsockopt or by cmsg affects route policy lookup for IPv4 and IPv6 sends.

## Important APIs and Data Structures
The script uses one namespace, a dummy interface with IPv4/IPv6 addresses, `MARK=1000`, and policy rules that route marked traffic to a prohibit table. `check_result()` counts total and failed cases.

## Control Flow
After namespace and dummy-interface setup, it adds IPv4 and IPv6 `fwmark` rules for `MARK` pointing at table 300 and installs prohibit routes in that table. The test matrix iterates over `setsock`, `cmsg`, and `both`, over IPv4/IPv6, and over UDP, ICMP, and raw modes. It first sends with `MARK + 1` and expects success, then sends with `MARK` and silent-send enabled and expects `cmsg_sender` to fail because the prohibit route is selected.

## Dependencies
The script depends on `lib.sh`, `ip`, the local `cmsg_sender` binary, policy routing support, dummy devices, and privileges for marks/raw packets. It enables `net.ipv4.ping_group_range` for ICMP ping sockets.

## Integration Points
This is a focused consumer of `cmsg_sender` options `-M` for setsockopt `SO_MARK` and `-m` for cmsg `SO_MARK`.

## Risks
There is a dormant `diff` branch in the option selection, but the outer loop does not include `diff`. The result model assumes that a prohibit route causes send failure consistently across tested protocols.

## Test and Build Signals
Success prints `OK` and exits 0. Any unexpected pass or failure increments `BAD` and exits 1. Namespace cleanup runs from the EXIT trap.
