# Research: sources/linux/net/8021q/vlan_gvrp.c

## Purpose
This file adapts the generic GARP applicant implementation to VLAN GVRP registration.

## Important APIs/data structures
- `vlan_gvrp_app` is a `struct garp_application` for GVRP with multicast address `01:80:c2:00:00:21`.
- `GVRP_ATTR_VID` is the VLAN ID attribute type.
- `vlan_gvrp_request_join()` and `vlan_gvrp_request_leave()` advertise or withdraw a VLAN ID.
- `vlan_gvrp_init_applicant()` and `vlan_gvrp_uninit_applicant()` manage per-real-device applicant state.

## Control flow
Initialization registers the GVRP application with GARP. When a VLAN device with `ETH_P_8021Q` protocol joins, its VLAN ID is converted to big-endian and passed to `garp_request_join()` on the real device. Leave mirrors the same path through `garp_request_leave()`. Applicant init/uninit is called by VLAN registration when the first/last VLAN on a real device appears or disappears.

## Dependencies
The file depends on `net/garp.h`, VLAN private structures, and Ethernet/VLAN protocol constants.

## Integration points
`vlan.c` invokes these functions during VLAN device registration, unregistration, open, stop, and flag changes. `garp.c` owns the actual state machine and PDU transmission.

## Risks
The wrapper ignores non-802.1Q VLAN protocols, so 802.1ad VLANs are not advertised through GVRP here. Correct behavior relies on callers initializing applicants before requesting joins. VLAN ID endian conversion must match GVRP attribute format.

## Test/build signals
Build requires `CONFIG_VLAN_8021Q_GVRP` and GARP. Runtime tests should toggle the GVRP flag on VLAN devices, verify GARP joins/leaves on open/close, and confirm non-802.1Q VLANs are ignored.
