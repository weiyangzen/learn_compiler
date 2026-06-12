# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.c

## Purpose
`ice_vsi_vlan_lib.c` implements the generic VSI VLAN operations used by PF, VF, and SF-specific op tables. It handles VLAN filter add/delete, inner and outer VLAN stripping/insertion, port VLAN programming, Rx VLAN pruning, Tx VLAN antispoofing, and port VLAN clearing through VSI context Admin Queue updates.

## Important APIs/Data Structures
Public functions include `ice_vsi_add_vlan`, `ice_vsi_del_vlan`, inner offload helpers, outer offload helpers, `ice_vsi_set_inner_port_vlan`, `ice_vsi_clear_inner_port_vlan`, `ice_vsi_set_outer_port_vlan`, `ice_vsi_clear_outer_port_vlan`, `ice_vsi_clear_port_vlan`, and Rx/Tx filtering toggles. `struct ice_vlan` supplies TPID/VID/priority. `struct ice_vsi_vlan_info` caches VLAN-related VSI context fields so port VLAN clearing can restore prior settings.

## Control Flow
Filter add/delete first validate TPID and then call switch filter add/remove helpers while maintaining `vsi->num_vlan`. Inner insertion/stripping updates `inner_vlan_flags`; stripping changes Rx descriptor versus packet behavior, while insertion enables Tx descriptor/software insertion mode. Port VLAN setup saves current VLAN context, programs port-based VLAN fields, enables pruning, and configures stripping/insertion behavior so the guest or VSI is isolated from the port VLAN tag. Outer operations are DVM-specific and translate TPID to VSI context tag type before updating `outer_vlan_flags`. `ice_vsi_clear_port_vlan` resets both inner and outer port VLAN fields and restores default DVM/SVM VLAN modes.

## Dependencies
The file includes `ice_vsi_vlan_lib.h`, `ice_lib.h`, `ice_fltr.h`, and `ice.h`. It depends on `ice_update_vsi`, AQ VSI property bits, switch VLAN filter helpers, `ice_is_dvm_ena`, netdev promiscuous flags, and Linux VLAN constants.

## Integration Points
Type-specific op tables in PF/VF/SF VLAN files point to these functions. VF reset replay calls VLAN ops to restore port VLAN or VLAN 0. Spoof-check logic in `ice_vf_lib.c` uses Tx VLAN filtering toggles. Virtchnl VLAN handlers indirectly invoke these functions through selected op tables.

## Risks
Port VLAN programming changes multiple hardware policy bits, and failure after saving state can leave software and hardware partially divergent. Outer VLAN stripping and insertion share one TPID field in the VSI context, so enabling one can affect the other. Rx pruning intentionally refuses to enable while the netdev is promiscuous, which can surprise callers expecting immediate filtering. Counter maintenance for `vsi->num_vlan` treats `-EEXIST`, `-ENOENT`, and `-EBUSY` as benign.

## Test/Build Signals
Validate VLAN add/delete, duplicate add, missing delete, invalid TPID rejection, inner offload toggles, outer offload toggles in DVM, port VLAN set/clear for SVM and DVM, pruning behavior under promiscuous mode, and Tx VLAN antispoof toggles. Hardware AQ error logs from `ice_update_vsi` are key failure signals.
