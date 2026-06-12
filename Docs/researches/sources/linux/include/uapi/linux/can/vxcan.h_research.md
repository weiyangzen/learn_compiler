# Research: sources/linux/include/uapi/linux/can/vxcan.h

## Purpose
This header defines the netlink attribute namespace for vxcan, the virtual CAN tunnel pair device.

## Important APIs/data structures
The enum contains `VXCAN_INFO_UNSPEC`, `VXCAN_INFO_PEER`, and `__VXCAN_INFO_MAX`, with `VXCAN_INFO_MAX` defined as the last valid attribute. `VXCAN_INFO_PEER` identifies peer-link configuration data.

## Control flow
There is no executable control flow. User space configures vxcan links through rtnetlink, passing attributes from this namespace when creating paired devices.

## Dependencies
The header is standalone and relies only on generic netlink/rtnetlink context from including code.

## Integration points
It integrates with virtual CAN networking setup tools and kernel vxcan link creation. It is analogous to veth peer attributes but for CAN devices.

## Risks
The enum is small but ABI-stable; new attributes must be appended before `__VXCAN_INFO_MAX`. Users need the broader rtnetlink schema to interpret the peer payload correctly.

## Test/build signals
Runtime signals include creating a vxcan pair through `ip link` or netlink and verifying the peer interface appears and transports CAN frames. Build signals are inclusion in vxcan-aware network tooling.
