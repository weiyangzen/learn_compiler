# Research: sources/linux/include/linux/seg6_genl.h

## Purpose
This header is the kernel wrapper for generic-netlink ABI definitions related to IPv6 Segment Routing.

## Important APIs/Data Structures
It introduces no local APIs. It includes `uapi/linux/seg6_genl.h`, which contains the generic-netlink command, attribute, and family definitions shared with user space.

## Control Flow
No executable control flow exists in this file. Kernel generic-netlink handlers include it to use the shared SRv6 netlink constants and layouts.

## Dependencies
The only direct dependency is `uapi/linux/seg6_genl.h`.

## Integration Points
It connects SRv6 kernel netlink handling with user-space tools that configure or query Segment Routing state through generic netlink.

## Risks
The wrapper provides no validation; handlers must still validate attribute presence, type, and length. ABI compatibility depends on the uapi definitions.

## Test/Build Signals
Build signals include successful compilation of SRv6 netlink code. Runtime signals include netlink command compatibility with user-space tooling and correct policy validation in consumers.
