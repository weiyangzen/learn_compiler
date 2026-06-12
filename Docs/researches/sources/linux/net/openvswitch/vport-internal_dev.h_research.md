# Research: sources/linux/net/openvswitch/vport-internal_dev.h

## Purpose
`vport-internal_dev.h` declares the Open vSwitch internal-device backend interface. Internal devices are Linux netdevices created by OVS to represent datapath-local ports.

## Important APIs/Data Structures
The header declares `ovs_is_internal_dev()`, `ovs_internal_dev_get_vport()`, `ovs_internal_dev_rtnl_link_register()`, and `ovs_internal_dev_rtnl_link_unregister()`.

## Control Flow
Common code can test whether a `net_device` is an OVS internal device, recover the owning vport, and register or unregister the rtnl link type plus vport backend during OVS module lifecycle.

## Dependencies
The header depends on `datapath.h` and `vport.h` for datapath and vport types.

## Integration Points
`vport-internal_dev.c` implements the declarations. `vport-netdev.c` uses `ovs_is_internal_dev()` to prevent an internal OVS device from being added as an ordinary netdev vport.

## Risks
The detection function depends on matching the internal netdev ops table, so any changes to internal-device setup must preserve that identity. The register/unregister calls must stay paired with module lifecycle.

## Test/Build Signals
Build signals include successful references from netdev and datapath lifecycle code. Runtime tests should create an internal port, confirm lookup from netdevice to vport, reject adding it as a netdev port, and unregister cleanly.
