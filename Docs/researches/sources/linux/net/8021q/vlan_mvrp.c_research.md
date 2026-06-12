# Research: sources/linux/net/8021q/vlan_mvrp.c

## Purpose
This file adapts the generic MRP applicant implementation to VLAN MVRP registration.

## Important APIs/data structures
- `vlan_mrp_app` is a `struct mrp_application` for MVRP.
- The application uses EtherType `ETH_P_MVRP`, multicast address `01:80:c2:00:00:21`, version `0`, and VID attribute type.
- `vlan_mvrp_request_join()` and `vlan_mvrp_request_leave()` publish VLAN ID membership.
- Applicant init/uninit functions delegate to MRP core.

## Control flow
Module initialization registers the MVRP application with `mrp_register_application()`. Join and leave calls check that the VLAN protocol is 802.1Q, encode the VLAN ID as big-endian, and pass it to the MRP join/leave API on the real device. Per-device applicant state is created and destroyed by the surrounding VLAN registration lifecycle.

## Dependencies
The file depends on `net/mrp.h`, VLAN private structures, `if_ether.h`, and VLAN constants.

## Integration points
`vlan.c` calls this wrapper for registration, unregistration, open, stop, and flag changes. `mrp.c` handles timers, state machine, packet parsing, and transmission.

## Risks
802.1ad VLANs are not advertised through this wrapper. Applicant state must exist before joins are requested. MVRP is not backward compatible with GVRP, so enabling both protocols can produce separate advertisements through different cores.

## Test/build signals
Build requires `CONFIG_VLAN_8021Q_MVRP` and MRP. Runtime validation should include MVRP flag toggles, join/leave PDU emission, applicant cleanup, and ignoring S-tag VLAN devices.
