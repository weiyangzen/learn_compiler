# Research: sources/linux/tools/testing/selftests/net/broadcast_pmtu.sh

## Purpose
This script verifies that a broadcast route's MTU is respected when sending large IPv4 broadcast pings.

## Important APIs/Data Structures
It defines client/server namespaces, IPv4 addresses, a broadcast destination, and uses `CLIENT_BROADCAST_ENTRY` to capture and rewrite the local broadcast route with `mtu 1500`.

## Control Flow
Setup creates namespaces and a veth pair, sets client MTU to 9000 and server MTU to 1500, assigns addresses, reads the client's local broadcast route, deletes it, re-adds it with explicit MTU 1500, and allows broadcast echo replies in the server namespace. The main command then sends an 8000-byte broadcast ping with `-M want` and expects the route MTU behavior to make the test outcome meaningful.

## Dependencies
It requires root, network namespaces, veth, IPv4 ping, route manipulation support, and sysctl access.

## Integration Points
The top-level net Makefile includes it as a shell test. It targets IPv4 broadcast routing and PMTU handling.

## Risks
The script has no explicit skip checks for required tools. It relies on parsing the full `ip route show table local type broadcast` output into an array and replaying it with an added MTU.

## Test/Build Signals
Success prints `Testing for broadcast route MTU` and exits with the ping status. Failure is a nonzero ping or setup status.
