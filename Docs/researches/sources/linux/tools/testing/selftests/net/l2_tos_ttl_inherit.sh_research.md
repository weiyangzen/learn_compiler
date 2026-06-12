# Research: sources/linux/tools/testing/selftests/net/l2_tos_ttl_inherit.sh

## Purpose
This script verifies TOS and TTL/hop-limit inheritance or fixed setting for L2 tunnel devices carrying IPv4, IPv6, and ARP-like payloads over IPv4 or IPv6 outer headers. It covers GRE tap, VXLAN, and Geneve where supported.

## Important APIs and Data Structures
Generated namespaces `NS0` and `NS1` are connected by a veth pair. `setup()` creates the requested tunnel type, outer address family, optional VLAN, and inner addresses while choosing randomized expected TOS and TTL values. `verify()` starts ping traffic, captures one outer packet with `tcpdump`, parses `tos`/`class` and `ttl`/`hlim`, and compares against expected values.

## Control Flow
The script checks root and `tcpdump`, installs cleanup traps, prints a table, tries to `modprobe` each tunnel type, and for each supported type iterates outer IPv4/IPv6, inner IPv4/IPv6/other, inherited vs fixed TOS/TTL, and VLAN on/off. Each case creates a fresh topology, captures and evaluates one packet, then deletes the namespaces.

## Dependencies
It depends on `/bin/sh`, root privileges, iproute2 tunnel support, `tcpdump`, ping, `modprobe`, GRE/VXLAN/Geneve modules, VLAN support, and IPv4/IPv6 networking.

## Integration Points
The test directly targets L2 tunnel device options `tos` and `ttl` across encapsulation protocols. It does not use `lib.sh`, but follows kselftest skip/fail exit codes.

## Risks
The parser depends on `tcpdump` text format and exact packet offsets, which vary with encapsulation and VLAN. Random expected values help avoid defaults but can complicate reproducing failures. Unsupported modules are silently skipped by continuing to the next type.

## Test/Build Signals
No build step exists. The output table reports `OK` or `FAIL` per scenario. The final exit is zero if all executed cases pass, one if any fail, or four for initial skip conditions.
