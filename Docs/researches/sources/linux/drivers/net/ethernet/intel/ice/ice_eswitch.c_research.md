# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_eswitch.c

## Purpose
`ice_eswitch.c` implements ICE switchdev eswitch mode management and port representor attachment. It reconfigures the uplink VSI for switchdev operation, creates/destroys VF and SF representors, maps representor traffic through metadata destinations, and provides Tx/Rx helpers for forwarding packets to uplink or representee VSIs.

## Important APIs and Data Structures
- Public mode APIs: `ice_eswitch_mode_set()`, `ice_eswitch_mode_get()`, and `ice_is_eswitch_mode_switchdev()`.
- Public attach/detach APIs: `ice_eswitch_attach_vf()`, `ice_eswitch_detach_vf()`, `ice_eswitch_attach_sf()`, and `ice_eswitch_detach_sf()`.
- Packet path APIs: `ice_eswitch_port_start_xmit()`, `ice_eswitch_set_target_vsi()`, and `ice_eswitch_get_target()`.
- VSI configuration helpers: `ice_eswitch_cfg_vsi()`, `ice_eswitch_decfg_vsi()`, and `ice_eswitch_update_repr()`.
- Internal environment helpers configure default VSI filters, VLAN zero, LLDP handling, local loopback, VLAN RX filtering, representor metadata, and xarray representor storage.
- Uses `struct ice_repr`, `struct metadata_dst`, PF eswitch fields, VSI state, xarrays, and devlink eswitch mode constants.

## Control Flow
- `ice_eswitch_mode_set()` only records the requested mode and initializes/destroys the representor xarray; it refuses mode changes when VFs exist and refuses switchdev when ADQ is active.
- The first representor attach in switchdev mode triggers `ice_eswitch_enable_switchdev()`, which picks the main VSI as uplink, rejects uplinks already enslaved to a bridge, applies switchdev-specific hardware filters, initializes bridge offloads, and marks the eswitch running.
- `ice_eswitch_attach()` stops representor queues, calls the representor-specific add operation, allocates metadata destination state, inserts the representor into `pf->eswitch.reprs`, stores the returned representor ID, and restarts queues.
- Detach removes the representor from hardware and xarray, disables switchdev resources when the last representor is gone, releases metadata, destroys the representor, and clears devlink rate topology when no representors remain.
- `ice_eswitch_port_start_xmit()` converts packets sent on a representor netdev into packets queued on the uplink lower device with a metadata destination that carries the target VSI.
- `ice_eswitch_set_target_vsi()` emits Tx context descriptor information for either uplink switching or a specific VSI based on skb metadata.
- `ice_eswitch_get_target()` decodes `src_vsi` from the Rx descriptor and maps it to a representor netdev, falling back to the ring netdev.

## Dependencies
- Includes ICE core, library, eswitch, bridge offload, filter, representor, devlink, and TC helper headers.
- Depends on representor operations from `ice_repr` creation/destruction and queue start/stop helpers.
- Depends on switchdev bridge offload lifecycle functions from `ice_eswitch_br.c`.
- Uses devlink locking for VF attach/detach paths and xarray operations for representor lookup.
- Packet forwarding depends on kernel metadata destinations (`METADATA_HW_PORT_MUX`) and skb destination handling.

## Integration Points
- Devlink eswitch mode operations call `ice_eswitch_mode_get()` and `ice_eswitch_mode_set()`.
- VF/SF provisioning code calls attach/detach helpers when representors should appear or disappear.
- Tx path code calls `ice_eswitch_set_target_vsi()` to fill ICE Tx context descriptors.
- Rx path code calls `ice_eswitch_get_target()` to deliver packets to representor netdevs.
- Bridge offloads are initialized and deinitialized alongside switchdev enable/disable through `ice_eswitch_br_offloads_init()` and `ice_eswitch_br_offloads_deinit()`.

## Risks
- `ice_eswitch_mode_set()` changes mode state separately from switchdev resource enablement; callers must understand that actual hardware setup is deferred until representor attach.
- Error unwinds in `ice_eswitch_setup_env()` must restore LLDP, filters, VLAN filtering, default VSI state, local loopback, and carrier state consistently.
- Representor ID reload in `ice_eswitch_update_repr()` erases and reinserts xarray entries; insertion failure can leave lookup behavior degraded while the representor object still exists.
- Packet metadata handling assumes `repr->dst` is configured; transmit before setup or after release would be unsafe.
- Mode changes are blocked when VFs exist but SF interactions rely on attach/detach paths enforcing correct ordering.

## Test and Build Signals
- Build coverage requires `CONFIG_ICE_SWITCHDEV`; otherwise `ice_eswitch.h` exposes no-op or `-EOPNOTSUPP` stubs.
- Runtime signals include devlink mode changes, representor netdev creation/destruction, switchdev bridge offload initialization, and packet delivery through representor Tx/Rx paths.
- Negative tests should cover mode change with existing VFs, switchdev enable while ADQ is active, uplink already in a bridge, and attach failures at representor add, metadata allocation, or xarray insertion.
- Packet tests should confirm metadata-directed Tx reaches the correct VSI and Rx `src_vsi` maps to the expected representor.
