# Research: sources/linux/include/linux/mpls.h

## Purpose
`mpls.h` provides kernel convenience masks derived from the UAPI MPLS label-stack bit layout.

## Important APIs/Data Structures
It includes `uapi/linux/mpls.h` and defines `MPLS_TTL_MASK`, `MPLS_BOS_MASK`, `MPLS_TC_MASK`, and `MPLS_LABEL_MASK` by shifting the UAPI label-stack masks into field-local positions.

## Control Flow
No runtime control flow exists. MPLS code uses these masks after shifting label-stack fields to validate or extract TTL, bottom-of-stack, traffic-class, and label values.

## Dependencies
It depends entirely on the UAPI MPLS constants and their field shifts.

## Integration Points
Used by MPLS forwarding, tunnel, netlink, and route code that needs kernel-local field masks.

## Risks
If UAPI field definitions change, derived masks must continue to match. Incorrect masks can misparse label stack entries while still compiling.

## Test/Build Signals
Build signals are MPLS networking compilation. Runtime signals include MPLS route add/delete tests, packet forwarding, TTL handling, and label-stack parsing.
