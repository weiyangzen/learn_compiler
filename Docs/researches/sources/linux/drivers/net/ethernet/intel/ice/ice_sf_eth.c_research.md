# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sf_eth.c

## Purpose
`ice_sf_eth.c` implements Ethernet subfunction auxiliary-device support for the ICE driver. It activates a dynamic port as a subfunction, probes/removes the auxiliary device, configures the VSI, creates devlink and netdev objects, and tears everything down on deactivation.

## Important APIs/Data Structures
- `ice_sf_driver_register` and `ice_sf_driver_unregister` register or unregister the auxiliary driver named `sf`.
- `ice_sf_eth_activate` allocates an auxiliary ID, creates `struct ice_sf_dev`, initializes the auxiliary device, and attaches it to the dynamic port.
- `ice_sf_eth_deactivate` deletes and uninitializes the auxiliary device associated with a dynamic port.
- `struct ice_sf_dev` binds an `auxiliary_device` to an ICE dynamic port and subfunction private state.
- `struct ice_sf_priv` stores the owning SF device and its devlink port.
- `ice_sf_netdev_ops` reuses standard ICE netdev operations for open, stop, xmit, VLAN add/delete, MTU change, stats, timeout, XDP, XDP xmit, and AF_XDP wakeup.
- `ice_sf_aux_id` is an allocating xarray used to give auxiliary devices stable IDs.

## Control Flow
- Activation allocates an auxiliary ID, allocates `ice_sf_dev`, fills auxiliary device fields, calls `auxiliary_device_init`, adds the device, and stores it on `dyn_port`.
- Probe obtains the `ice_sf_dev` from the auxiliary device, prepares the dynamic port VSI as `ICE_VSI_SF`, allocates SF devlink private state, locks devlink, configures the VSI, updates eswitch representation, creates the SF devlink port, configures/registers a netdev, links the dynamic-port devlink port to the SF devlink instance, adds NAPI, registers devlink, unlocks, and marks the dynamic port attached.
- Probe unwind tears down in reverse order: netdev, devlink port, VSI config, devlink instance.
- Remove locks devlink, closes the VSI, unregisters/frees the netdev, destroys the SF devlink port, unregisters/frees devlink, deconfigures the VSI, and clears attachment.
- Device release erases the auxiliary ID and frees the SF device after auxiliary core lifetime ends.

## Dependencies
- Includes core ICE headers for VSI/netdev operations, TX/RX, filters, devlink, and subfunction structures.
- Uses Linux auxiliary bus APIs, netdev allocation/registration, devlink locking and registration, xarray allocation, and netlink extack messages.
- Depends on ICE helpers including `ice_vsi_cfg`, `ice_vsi_decfg`, `ice_allocate_sf`, `ice_devlink_create_sf_dev_port`, `ice_devlink_destroy_sf_dev_port`, `ice_eswitch_update_repr`, `ice_napi_add`, and shared netdev/XDP operations.

## Integration Points
- Dynamic port management calls `ice_sf_eth_activate` and `ice_sf_eth_deactivate` when creating or removing Ethernet subfunctions.
- The auxiliary bus calls `ice_sf_dev_probe` and `ice_sf_dev_remove` after activation/deactivation.
- The resulting netdev uses the same datapath and VLAN operation hooks as other ICE netdevs, but is backed by an `ICE_VSI_SF` VSI.
- Devlink integration links the subfunction devlink instance and devlink port with the dynamic port.

## Risks
- `ice_sf_cfg_netdev` returns `-ENOMEM` on `register_netdev` failure instead of preserving the actual registration error.
- Probe cleanup must remain in exact reverse order; missing devlink unlocks or double frees would affect auxiliary-device lifetime.
- `ice_sf_eth_deactivate` assumes `dyn_port->sf_dev` is valid and activation completed far enough to add the auxiliary device.
- The netdev state bits must track allocation and registration precisely to avoid later teardown paths treating an unregistered netdev as live.
- Device release owns xarray cleanup and `kfree(sf_dev)`, so callers must not free `sf_dev` directly after successful auxiliary-device init.

## Test/Build Signals
- Build should validate auxiliary bus registration, devlink APIs, netdev operation prototypes, and `SET_NETDEV_DEVLINK_PORT` availability.
- Runtime tests should create and delete an Ethernet subfunction, verify devlink port linkage, netdev registration, carrier-off start state, NAPI setup, and cleanup on probe failure at each unwind label.
- Negative signals include leaked xarray IDs, stale `dyn_port->attached`, missing devlink unregister, or netdev state bits left set after remove.
