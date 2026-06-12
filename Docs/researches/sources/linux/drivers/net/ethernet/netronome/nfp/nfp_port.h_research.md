# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_port.h

## Purpose
Defines the common NFP port model and declares helpers for port lookup, naming, TC setup, feature validation, physical-port configuration, devlink port registration, and port-table refresh.

## Important APIs/Data Structures
- `enum nfp_port_type` identifies invalid, physical, PF, and VF ports.
- `enum nfp_port_flags` currently defines `NFP_PORT_CHANGED`.
- `struct nfp_port` stores the associated netdev, type, flags, TC offload count, app pointer, link callback, devlink port, and a union of physical-port or vNIC-port fields.
- MAC stats offsets define the physical MAC statistics block from `0x0000` to `0x0200`.
- Declares `nfp_port_*()` helpers plus `nfp_net_refresh_*()` and devlink port register/unregister hooks.

## Control Flow
This header is declarative except for `nfp_port_is_vnic()`, which treats PF and VF logical ports as vNIC ports. Runtime flow is implemented in `nfp_port.c` and PF refresh code.

## Dependencies
Includes devlink declarations and forward-declares NFP app/PF/netdev types. It is used by representor, PF main, ethtool, and port implementation files.

## Integration Points
`struct nfp_port` is the common attachment point between netdevs, devlink ports, firmware ETH table entries, representors, and vNIC stats. MAC stats offsets are read by representor and ethtool statistics paths.

## Risks
The union fields are valid only for the matching `type`; misuse can read wrong state. `NFP_PORT_CHANGED` requires RTNL discipline when clearing. MAC statistics offsets are firmware ABI values and must remain stable.

## Test/Build Signals
Build signals include declarations matching `nfp_port.c` and users. Runtime signals include correct port type checks, devlink port registration, port refresh callbacks, physical MAC stat reads, and representor/vNIC port names matching kernel expectations.
