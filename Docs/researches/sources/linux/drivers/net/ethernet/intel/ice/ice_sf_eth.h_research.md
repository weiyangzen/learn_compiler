# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sf_eth.h

## Purpose
`ice_sf_eth.h` defines the Ethernet subfunction public interface and the small data structures used to bind an ICE dynamic port to a Linux auxiliary device and devlink instance.

## Important APIs/Data Structures
- `struct ice_sf_dev` embeds `struct auxiliary_device` and points to the associated `struct ice_dynamic_port` and `struct ice_sf_priv`.
- `struct ice_sf_priv` points back to the SF device and contains the SF `devlink_port`.
- `ice_adev_to_sf_dev` converts an auxiliary-device pointer into the surrounding `ice_sf_dev`.
- Public functions declare auxiliary driver registration, unregistration, Ethernet SF activation, and deactivation.

## Control Flow
- Driver init code registers the SF auxiliary driver through `ice_sf_driver_register`; exit paths call `ice_sf_driver_unregister`.
- Dynamic port activation creates an auxiliary device with `ice_sf_eth_activate`; auxiliary core probe later uses `ice_adev_to_sf_dev` to recover ICE state.
- Dynamic port deactivation calls `ice_sf_eth_deactivate`, causing auxiliary remove and release paths to run.

## Dependencies
- Includes `<linux/auxiliary_bus.h>` for auxiliary-device types and `"ice.h"` for ICE dynamic-port and driver structures.
- Depends on devlink types through `struct devlink_port` storage in `ice_sf_priv`.
- Uses `container_of` through the inline conversion helper.

## Integration Points
- Included by `ice_sf_eth.c` and dynamic-port/subfunction management code that activates or deactivates Ethernet SFs.
- Defines the cross-object references used by auxiliary bus callbacks, devlink port setup, and netdev/VSI configuration.

## Risks
- The bidirectional pointers between `ice_sf_dev`, `ice_dynamic_port`, and `ice_sf_priv` require disciplined lifetime ordering; stale pointers are possible if auxiliary release ordering changes.
- The inline conversion assumes the auxiliary device is embedded exactly as declared in `struct ice_sf_dev`.
- Public activation/deactivation declarations do not express whether `dyn_port->sf_dev` is valid or whether activation partially completed.

## Test/Build Signals
- Compile tests should ensure auxiliary bus and devlink type visibility with current kernel headers.
- Runtime validation should confirm activation, probe, remove, and release all agree on the same embedded `ice_sf_dev` object and do not leak IDs or private devlink state.
