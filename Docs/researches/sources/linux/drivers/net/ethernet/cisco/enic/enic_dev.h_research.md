# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_dev.h

## Purpose
This header declares enic device-command wrapper APIs and defines a proxy macro for issuing commands either to the PF/self vNIC or to a VF by index.

## Important APIs/data structures
`ENIC_DEVCMD_PROXY_BY_INDEX(vf, err, enic, vnicdevcmdfn, ...)` selects between direct `vnicdevcmdfn(enic->vdev, ...)` when `vf == PORT_SELF_VF` and `vnic_dev_cmd_proxy_by_index(enic->vdev, vf, vnicdevcmdfn, ...)` otherwise. Prototypes cover firmware info, statistics, station address add/delete, packet filtering, generic address add/delete, VLAN add/kill, notify unset, hang notify, ingress VLAN rewrite mode, enable/disable, interrupt coalescing timer info, and status-to-errno conversion.

## Control flow
The macro encodes the self-vs-VF command path. The declared functions are implemented in `enic_dev.c` and generally lock `enic->devcmd_lock` around firmware commands.

## Dependencies
It includes `vnic_dev.h` for device-command types and depends on `enic.h` state through users. The macro also depends on `PORT_SELF_VF`, visible through vNIC/VIC headers included elsewhere in the driver.

## Integration points
`enic_pp.c` uses the macro for port-profile provisioning of self or VF targets. `enic_main.c` and `enic_ethtool.c` use the declared wrappers for driver lifecycle, settings, and statistics.

## Risks
The macro evaluates its command arguments within two possible call forms, so callers must avoid side effects that would be unsafe in macro expansion. It stores status in a caller-provided `err` lvalue and does not perform locking itself. Direct users must understand whether a call needs external `devcmd_lock` protection.

## Test/build signals
Build signals include macro expansion compiling for both self and VF paths and no prototype mismatch with `enic_dev.c`. Runtime signals are correct PF/self behavior and correct VF proxy behavior during port-profile operations.
