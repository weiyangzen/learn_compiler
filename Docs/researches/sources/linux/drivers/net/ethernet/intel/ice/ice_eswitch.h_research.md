# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_eswitch.h

## Purpose
`ice_eswitch.h` declares the ICE switchdev eswitch interface used by the rest of the driver. It provides real function declarations when `CONFIG_ICE_SWITCHDEV` is enabled and safe stubs when switchdev support is not built.

## Important APIs and Data Structures
- Representor lifecycle declarations: `ice_eswitch_attach_vf()`, `ice_eswitch_detach_vf()`, `ice_eswitch_attach_sf()`, and `ice_eswitch_detach_sf()`.
- Devlink mode declarations: `ice_eswitch_mode_get()`, `ice_eswitch_mode_set()`, and `ice_is_eswitch_mode_switchdev()`.
- Representor/VSI update and queue helpers: `ice_eswitch_update_repr()` and `ice_eswitch_stop_all_tx_queues()`.
- Packet path declarations: `ice_eswitch_set_target_vsi()`, `ice_eswitch_port_start_xmit()`, and `ice_eswitch_get_target()`.
- VSI slow-path helpers: `ice_eswitch_cfg_vsi()` and `ice_eswitch_decfg_vsi()`.
- Includes `net/devlink.h` and local `devlink/port.h` for mode and port integration.

## Control Flow
- The header selects between two implementations at compile time.
- In switchdev builds, calls are resolved to implementations in `ice_eswitch.c`.
- In non-switchdev builds, attach and configuration functions return `-EOPNOTSUPP`, mode get reports legacy mode, mode checks return false, representor Tx returns `NETDEV_TX_BUSY`, and Rx target lookup returns the original ring netdev.

## Dependencies
- Depends on core networking types: `struct devlink`, `struct netlink_ext_ack`, `struct sk_buff`, `struct net_device`, and `netdev_tx_t`.
- Depends on ICE-local types referenced in prototypes, including `struct ice_pf`, `struct ice_vf`, `struct ice_dynamic_port`, `struct ice_tx_offload_params`, `struct ice_rx_ring`, `struct ice_vsi`, and receive descriptor types.
- Compile-time behavior depends on `CONFIG_ICE_SWITCHDEV`.

## Integration Points
- Included by ICE code that needs eswitch operations without open-coding `#ifdef CONFIG_ICE_SWITCHDEV`.
- Provides the stable interface for devlink mode handlers, VF/SF lifecycle, representor netdev operations, Tx descriptor setup, Rx steering, and VSI switchdev configuration.
- The fallback stubs define legacy behavior for builds without switchdev support.

## Risks
- Stub behavior must remain semantically compatible with call sites; for example, returning the ring netdev from `ice_eswitch_get_target()` is the expected non-switchdev fallback.
- Any prototype changes in `ice_eswitch.c` must be mirrored here for switchdev builds and in stubs for non-switchdev builds.
- Callers that treat stub `-EOPNOTSUPP` as fatal can alter behavior between switchdev and non-switchdev configurations.

## Test and Build Signals
- Build with `CONFIG_ICE_SWITCHDEV=y/m` should type-check against the real implementations in `ice_eswitch.c`.
- Build with `CONFIG_ICE_SWITCHDEV=n` should still compile all call sites through the inline stubs.
- Runtime tests in non-switchdev builds should observe legacy devlink mode and no representor forwarding.
- Runtime tests in switchdev builds should verify that the declared entry points are reachable from devlink, VF/SF setup, and packet paths.
