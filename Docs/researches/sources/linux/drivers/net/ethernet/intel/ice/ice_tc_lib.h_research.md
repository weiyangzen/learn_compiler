# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_tc_lib.h

## Purpose
`ice_tc_lib.h` defines the TC flower offload contract shared by the ice TC implementation and the rest of the driver. It names supported flower match fields, declares the parsed filter/action data structures, and exposes add/delete/replay and LLDP helper APIs.

## Important APIs/data structures
The flag macros `ICE_TC_FLWR_FIELD_*` encode supported flower keys such as MAC, VLAN/CVLAN, IPv4/IPv6, L4 ports, tunnel tenant IDs, GTP/PFCP metadata, PPPoE, L2TPv3, ToS/TTL, VLAN priority, and VLAN TPID. `struct ice_tc_flower_action` stores forwarding target data for TC class or queue and an `enum ice_sw_fwd_act_type`. Header models include `ice_tc_vlan_hdr`, `ice_tc_pppoe_hdr`, `ice_tc_l2_hdr`, `ice_tc_l3_hdr`, `ice_tc_l2tpv3_hdr`, `ice_tc_l4_hdr`, and aggregate `ice_tc_flower_lyr_2_4_hdrs`. `struct ice_tc_flower_fltr` is the main per-rule object, carrying list node, cookie, hardware rule IDs, destination/source VSI, direction, outer/inner headers, tunnel metadata, flags, action, and extack pointer.

## Control flow
The header itself has no complex runtime flow, but its inline helpers guide call sites. `ice_is_chnl_fltr()` classifies ADQ/channel filters by action destination: `ICE_FWD_TO_VSI` must target an ADQ TC range, while `ICE_FWD_TO_Q` must resolve to an `ICE_VSI_CHNL`. `ice_chnl_dmac_fltr_cnt()` exposes PF DMAC channel filter count. `ice_is_forward_action()` limits forward-action recognition to VSI and queue forwarding.

## Dependencies
It depends on Linux bit helpers, PFCP metadata, Ethernet/IP kernel types, `struct ice_pf`, `struct ice_vsi`, `struct ice_netdev_priv`, `enum ice_sw_fwd_act_type`, and TC flower declarations supplied by other ice and kernel headers.

## Integration points
The declarations are consumed by TC setup code, ADQ logic, eswitch representor paths, reset replay, and VF LLDP control. The flag namespace must match parsing and rule-fill logic in `ice_tc_lib.c`.

## Risks
Adding a flag without updating lookup counting and rule fill can produce malformed hardware rules. The `ice_tc_l3_hdr` union aliases IPv4 and IPv6 fields via macros, so callers must use the correct address family. Channel-filter classification depends on destination VSI state already being resolved.

## Test/build signals
Build coverage is mostly compile-time: all prototypes must match implementation signatures, flag values must fit the `u32 flags` field, and structure members must satisfy `ice_tc_lib.c`. Runtime validation is indirect through TC flower add/delete, ADQ queue/class forwarding, switchdev redirect/drop/mirror, and LLDP helper behavior.
