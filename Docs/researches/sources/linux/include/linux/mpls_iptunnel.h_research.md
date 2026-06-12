# Research: sources/linux/include/linux/mpls_iptunnel.h

## Purpose
`mpls_iptunnel.h` is the kernel include wrapper for MPLS IP tunnel UAPI definitions.

## Important APIs/Data Structures
It exposes the declarations and constants from `uapi/linux/mpls_iptunnel.h` without adding additional kernel-only structures or helpers.

## Control Flow
No control flow exists; including code consumes the UAPI tunnel attributes and constants directly.

## Dependencies
It depends on the UAPI MPLS IP tunnel header.

## Integration Points
Used by MPLS tunnel, lightweight tunnel, and netlink code that shares attribute definitions with userspace.

## Risks
The wrapper is thin, so the main risk is assuming it provides kernel-only validation. Behavior follows the UAPI header and implementation code.

## Test/Build Signals
Build signals are MPLS tunnel-related networking compilation. Runtime signals include netlink tunnel creation and MPLS encapsulation tests.
