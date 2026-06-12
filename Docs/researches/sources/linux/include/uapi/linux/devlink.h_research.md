# Research: sources/linux/include/uapi/linux/devlink.h

## Purpose
This header defines the generic-netlink ABI for devlink, the management interface for network physical devices, ports, shared buffers, eswitches, resources, parameters, regions, health reporters, flash updates, traps, rates, line cards, and selftests.

## Important APIs/Data Structures
The family is `devlink` version `0x1` with config multicast group. `enum devlink_command` defines object lifecycle, get/set, dump, reload, flash, trap, rate, linecard, and selftest operations. Supporting enums define port type/flavour/function state, shared-buffer pool/threshold types, eswitch modes, parameter configuration modes, flash overwrite bits, trap actions/types, reload actions/limits, linecard states, variable attribute types, dpipe field/action/match IDs, resource scopes, and rate traffic-class attributes. `enum devlink_attr` is the large attribute namespace for all devlink objects.

## Control Flow
Userspace addresses a devlink instance by bus and device name, then issues command-specific netlink requests with typed attributes. Object families are manipulated through get/set/new/del command groups, with dumps for discovery and notifications for changes. Nested attributes describe complex objects such as dpipe tables, resources, params, health messages, function caps, and rate trees.

## Dependencies
The header depends on `linux/const.h` for bit helpers and on generic-netlink handling outside the file.

## Integration Points
It integrates NIC and switch ASIC drivers, `devlink` userspace tooling, network namespaces, firmware update flows, health recovery, drop/trap monitoring, resource sizing, port splitting, eswitch control, and linecard management.

## Risks
The command and attribute enums explicitly warn not to reorder or insert between existing values. Many attributes are nested or dynamic and require strict validation. Reload, flash, and function deletion operations have device-wide side effects.

## Test/Build Signals
Build signals include `iproute2`/devlink tooling and drivers compiling against the enum namespace. Runtime signals include successful instance dumps, port/resource/param operations, trap and health reporter reporting, flash progress notifications, reload statistics, and selftest results.
