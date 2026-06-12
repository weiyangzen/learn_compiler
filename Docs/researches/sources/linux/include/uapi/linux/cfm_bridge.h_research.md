# Research: sources/linux/include/uapi/linux/cfm_bridge.h

## Purpose
This header exposes constants and small data definitions for bridge Connectivity Fault Management frames, especially CCM packet sizing, offsets, opcodes, Maintenance End Point domains, directions, and supported CCM intervals.

## Important APIs/Data Structures
The exported structure is `struct br_cfm_common_hdr`, carrying the CFM common header fields `mdlevel_version`, `opcode`, `flags`, and `tlv_offset`. Enums define `BR_CFM_OPCODE_CCM`, port/VLAN domains, up/down MEP direction, and discrete CCM intervals from none through ten minutes.

## Control Flow
There is no executable control flow. CFM producers and parsers use the constants to compose or validate Ethernet CFM frames, then interpret enum values in netlink or driver-facing CFM configuration paths.

## Dependencies
The header depends on Linux integer types and Ethernet definitions from `linux/if_ether.h`.

## Integration Points
It integrates with bridge CFM code, userspace bridge tooling, packet encoders/decoders, and any ABI that reports or configures CFM MEP properties.

## Risks
The most important risk is layout drift: the frame-length and TLV-offset constants encode wire-format assumptions. Incorrect interval or direction mapping can cause peers to reject CCMs or report false continuity faults.

## Test/Build Signals
Build signals are inclusion by bridge CFM code and userspace tooling. Test signals include correct CCM frame lengths, expected opcode parsing, accepted interval values, and interoperability with CFM peers.
