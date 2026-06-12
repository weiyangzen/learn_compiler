# Research: sources/linux/include/uapi/linux/seg6_local.h

## Purpose
`seg6_local.h` defines rtnetlink attributes and action identifiers for SRv6 local segment endpoint behavior. It describes the ABI used to configure End, End.X, End.DX*, End.DT*, BPF, counters, and flavor options.

## Important APIs/Data Structures
The header exports attribute enums for action, SRH, table, nexthop, output interface, BPF program, VLANs, counters, flavors, and next-csid parameters. Action enums include core SRv6 endpoint actions such as End, End.X, End.T, End.DX2, End.DX6, End.DX4, End.DT6, End.DT4, B6, B6.Encaps, BPF, DT46, and uSID/next-csid related behavior. Additional enums define BPF program attributes, counter attributes, flavor attributes, and flavor operations.

## Control Flow
Userspace installs a route with SRv6 local action attributes. The kernel validates required attributes for the selected action, stores endpoint behavior state, and executes that behavior when packets arrive for the local segment. Optional counters and flavors modify accounting and segment interpretation.

## Dependencies
The header depends on `linux/seg6.h` for base SRv6 definitions and on rtnetlink route attribute conventions.

## Integration Points
Integration points include SRv6 endpoint routing, VRF/table lookups, BPF local processing, nexthop forwarding, counter dumps, and `iproute2` SRv6 local action configuration.

## Risks
Each action has different required attributes; accepting incomplete or incompatible combinations can misroute traffic. BPF program integration is safety-sensitive, and flavor/next-csid parameters alter address interpretation. Attribute numbering and action values must remain stable for `iproute2` compatibility.

## Test/Build Signals
Signals include route add/dump tests for each local action, packet forwarding tests for DX/DT behavior, BPF endpoint selftests, counter accounting tests, invalid attribute-combination rejection, and `iproute2` compatibility builds.

