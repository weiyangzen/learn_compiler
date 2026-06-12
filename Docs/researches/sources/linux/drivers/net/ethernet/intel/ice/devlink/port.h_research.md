# Research: sources/linux/drivers/net/ethernet/intel/ice/devlink/port.h

## Purpose
This header defines the dynamic devlink port data model and declares PF, VF, SF, and SF-device devlink port lifecycle helpers for the ice driver.

## Important APIs/Data Structures
- `struct ice_dynamic_port` tracks a dynamically added devlink port, including hardware MAC address, active/attached state bits, embedded `struct devlink_port`, owning PF, associated VSI, representor ID, subfunction number, and flavour-specific SF device pointer.
- `ice_devlink_port_to_dyn()` converts a `struct devlink_port *` back to its containing `struct ice_dynamic_port`.
- Lifecycle prototypes cover all dynamic ports, PF ports, VF ports, PCI SF ports, SF virtual device ports, and devlink `port_new`.

## Control Flow
The header describes a lifecycle where dynamic ports are allocated through `ice_devlink_port_new()`, registered with `ice_devlink_create_sf_port()`, optionally activated and attached by implementation code, exposed through SF device virtual ports, and eventually destroyed or bulk-deallocated.

## Dependencies
It includes the parent driver header `../ice.h` and SF Ethernet support `../ice_sf_eth.h`, so consumers get the PF/VSI/SF type context needed for dynamic port management. It also relies on devlink core structures through `ice.h` includes.

## Integration Points
`port.c` implements the declared functions. Eswitch and SF Ethernet code use `struct ice_dynamic_port` to connect devlink port state with representors, VSIs, auxiliary SF devices, and PF xarray storage.

## Risks
The structure owns state that spans devlink, eswitch, VSI, and auxiliary device lifetimes. Incorrect ordering can leave stale `devlink_port`, `vsi`, or `sf_dev` references. The comment contains a typo in `attached`, but the field itself is functional.

## Test/Build Signals
Compile-time signals are correct container conversion and prototype use by devlink, eswitch, and SF code. Runtime signals include successful dynamic SF port allocation, MAC/state operations, virtual SF device port registration, and bulk cleanup without leaked xarray entries.
