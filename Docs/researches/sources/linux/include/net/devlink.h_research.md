# Research: sources/linux/include/net/devlink.h

## Purpose
`devlink.h` defines the kernel driver API for the devlink generic-netlink interface that exposes physical/network device management, ports, resources, parameters, health reporters, regions, traps, line cards, rates, flash updates, and selftests.

## Important APIs/data structures
Major structures include `struct devlink`, `devlink_port`, port attribute variants, `devlink_rate`, linecard ops, dpipe objects, resource size params, parameter definitions, flash update params, region ops, health reporter ops, trap metadata/policers/groups/traps, `devlink_ops`, and `devlink_port_ops`. Important APIs cover allocation/register/free, explicit locking, port registration/type/attrs, linecard lifecycle, shared buffers, dpipe tables, resources, params, regions/snapshots, info versions, formatted health messages, health reporters, nested devlinks, flash status, trap registration/reporting, and compatibility helpers.

## Control flow
Drivers allocate a devlink instance with ops and private storage, register it, register ports/resources/params/regions/traps as needed, and implement `devlink_ops` callbacks invoked from netlink requests. Some APIs have locked `devl_*` variants that require explicit devlink instance locking. Feature-specific flows include reload down/up, flash update notifications, health report/recover/dump, trap init/action/report, and port function management.

## Dependencies
Dependencies include device model, netdevice, net namespaces, generic netlink/UAPI devlink enums, xarray/list/refcount/workqueue primitives, firmware loading, flow offload cookies, and optional `CONFIG_NET_DEVLINK`.

## Integration points
Devlink is a central integration point between drivers and userspace tooling for switch/NIC management. It also integrates with DSA, switchdev, health diagnostics, firmware management, trap telemetry, devlink port/netdevice mapping, and resource/parameter accounting.

## Risks
The API surface is broad and lock-sensitive. Mixing locked and unlocked variants, failing to unregister resources in reverse order, or providing inconsistent generic IDs/names can cause races or user ABI regressions. Trap and parameter macros must remain synchronized with documented UAPI names. Disabled `CONFIG_NET_DEVLINK` stubs return unsupported behavior for compatibility helpers.

## Test/build signals
Build signals include `CONFIG_NET_DEVLINK` and driver users of each feature. Runtime validation should cover devlink netlink commands for device info, reload, params, resources, ports, regions, health reporters, traps, flash update notifications, and disabled-config compatibility stubs.
