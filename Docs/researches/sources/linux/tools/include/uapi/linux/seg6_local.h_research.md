# Research: sources/linux/tools/include/uapi/linux/seg6_local.h

## Purpose
This header defines rtnetlink attribute and action identifiers for local SRv6 endpoint behaviors.

## Important APIs/Data Structures
`enum` action IDs include endpoint, endpoint with PSP/USP/USD variants, decapsulation into IPv4/IPv6, L2 decapsulation, table lookup, next-hop variants, BPF action, counters, and flavors. Attribute IDs include `SEG6_LOCAL_ACTION`, `SEG6_LOCAL_SRH`, `SEG6_LOCAL_TABLE`, `SEG6_LOCAL_NH4`, `SEG6_LOCAL_NH6`, `SEG6_LOCAL_IIF`, `SEG6_LOCAL_OIF`, BPF hook attributes, VRF table, counters, and flavor attributes. Flavor flags include PSP, USP, USD, and next-C-SID behavior.

## Control Flow
The header has no executable flow. Userspace encodes local SRv6 behavior as nested netlink attributes; the kernel endpoint implementation interprets action and flavor combinations when matching packets reach the route.

## Dependencies
It depends on `<linux/seg6.h>` for SRH definitions used by local actions.

## Integration Points
It integrates with SRv6 route management over rtnetlink, with `seg6.h` encapsulation definitions, and with BPF programs attached to SRv6 local actions.

## Risks
Action and attribute numbers are ABI-stable. Some actions require specific companion attributes such as table, nexthop, device, or BPF payload. Tools must reject unsupported combinations and handle kernels that lack newer flavor attributes.

## Test/Build Signals
Compilation validates include ordering. Runtime tests should add, dump, and delete routes for representative endpoint actions, verify BPF attribute handling, and confirm unsupported actions fail predictably.
