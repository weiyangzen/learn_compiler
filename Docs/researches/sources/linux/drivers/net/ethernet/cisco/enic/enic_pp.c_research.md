# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_pp.c

## Purpose
This file implements enic port-profile handling for dynamic vNIC self operations and SR-IOV VF operations. It validates target VF indexes, builds Cisco VIC provisioning information, applies or removes port profiles, handles port-profile request state machines, and maps firmware completion status to port-profile responses.

## Important APIs/data structures
Public APIs are `enic_is_valid_pp_vf`, `enic_process_set_pp_request`, and `enic_process_get_pp_request`. Important private helpers are `enic_set_port_profile`, `enic_unset_port_profile`, `enic_are_pp_different`, and request handlers for preassociate, disassociate, preassociate-with-resource-reservation, and associate. The main data structure is `struct enic_port_profile`, accessed through `ENIC_PP_BY_INDEX`, plus `struct vic_provinfo` TLV payloads.

## Control flow
`enic_is_valid_pp_vf` accepts `PORT_SELF_VF` only for dynamic vNICs and accepts non-self VFs only when PCI IOV is enabled, SR-IOV is active, and the VF index is in range. `enic_set_port_profile` requires a nonempty profile name, allocates a VIC provisioning info object, adds TLVs for profile name, client MAC, cluster-port UUID, optional instance and host UUIDs, and OS type, then issues `vnic_dev_init_prov2` directly or by VF proxy. `enic_unset_port_profile` issues `vnic_dev_deinit` and resets address lists for self.

The request handlers implement limited state behavior: plain preassociate returns unsupported; disassociate deregisters MAC addresses and unsets the profile; preassociate-RR may disassociate first, sets the profile, and enables standby when not part of associate; associate ensures a matching preassociate-RR exists or recreates it, enables active mode, and registers MAC addresses. `enic_process_set_pp_request` dispatches by request ID. `enic_process_get_pp_request` queries enable/deinit completion commands and translates firmware status to port-profile response codes.

## Dependencies
This file depends on Linux netdevice, etherdevice, RTNL-related definitions, IP headers, `vnic_vic.h`, `enic_res.h`, `enic.h`, `enic_dev.h`, and `enic_pp.h`. It relies on device-command proxy macros from `enic_dev.h` and status conversion from `enic_dev.c`.

## Integration points
`enic_main.c` calls port-profile processing from netdev VF port operations. `struct enic_port_profile` storage is allocated during probe in `enic_main.c`, sized for self or SR-IOV VFs. Firmware provisioning is performed through vNIC VIC APIs and proxied commands.

## Risks
Port-profile updates span provisioning TLV allocation, firmware commands, MAC filter registration, and state restoration. Failure paths must preserve or restore previous profile state correctly through `restore_pp`. VF validation differs by dynamic/self and SR-IOV configurations. Profile comparison includes name, UUIDs, and MAC address; missing fields can force disassociate/reassociate. The code uses formatted UUID/MAC strings in fixed buffers and depends on correct TLV sizes.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_PCI_IOV`. Runtime signals include valid `ndo_set_vf_port` and `ndo_get_vf_port` behavior, correct unsupported errors for invalid self/VF modes, successful provisioning commands, response codes matching firmware completion status, and address-list reset after self disassociation.
