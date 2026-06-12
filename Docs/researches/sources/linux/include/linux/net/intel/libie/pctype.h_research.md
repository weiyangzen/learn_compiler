# Research: sources/linux/include/linux/net/intel/libie/pctype.h

## Purpose
This header defines Intel Ethernet packet classifier type indexes used for RSS hash enable registers and virtchnl RSS hash enable communication.

## Important APIs/Data Structures
- `enum libie_filter_pctype` assigns numeric hardware classifier IDs for IPv4/IPv6 UDP, TCP, SCTP, other, fragments, FCoE classes, and L2 payload.
- Comments record reserved ranges and values unsupported on XL710/X710 devices.

## Control Flow
There is no executable flow. Drivers use the enum values to set hardware HENA bits or to communicate hash-enable choices over virtchnl.

## Dependencies
The header has no explicit includes in this subset.

## Integration Points
It integrates RSS configuration code, hardware register programming, and virtchnl APIs that refer to packet classifier indexes.

## Risks
The enum values are hardware-defined and sparse; treating them as compact array indexes without bounds checks can be wrong. Device-family support differs for some values, so drivers must apply capability checks before enabling them.

## Test/Build Signals
Build signals are use by RSS/virtchnl code. Runtime tests should validate RSS hash enable programming for supported PCTYPEs, rejection of unsupported XL710/X710 values, and correct virtchnl serialization.
