# Research: sources/linux/net/devlink/dev.c

## Purpose
`dev.c` implements devlink device-level generic netlink operations and driver-facing helpers: instance get/dump notifications, nested devlink attachment, reload and reload statistics, eswitch configuration, info/version reporting, flash update, compatibility helpers, and selftest query/run support.

## Important APIs/Data Structures
`struct devlink_info_req` carries an skb plus optional version enumeration callback for driver `info_get()` output. `struct devlink_reload_combination` describes invalid reload action/limit combinations. `struct devlink_flash_component_lookup_ctx` validates flash component names against component-type versions exposed by `info_get()`.

Exported APIs include `devl_nested_devlink_set()`, `devlink_is_reload_failed()`, `devlink_remote_reload_actions_performed()`, `devlink_reload()`, `devlink_reload_actions_valid()`, `devlink_info_*_put()` helpers, `devlink_flash_update_status_notify()`, `devlink_flash_update_timeout_notify()`, `devlink_compat_running_version()`, and `devlink_compat_flash_update()`.

Generic netlink handlers include `devlink_nl_get_doit()`, `devlink_nl_get_dumpit()`, `devlink_nl_reload_doit()`, `devlink_nl_eswitch_get_doit()`, `devlink_nl_eswitch_set_doit()`, `devlink_nl_info_get_doit()`, `devlink_nl_info_get_dumpit()`, `devlink_nl_flash_update_doit()`, selftests get/dump, and selftests run.

## Control Flow
Device get/dump paths fill a devlink handle, reload-failed state, reload statistics, remote reload statistics, and nested devlink handles. Registration and unregistration notification helpers emit device notifications and then walk feature subobjects in deterministic order.

Reload requests validate resources, action support, limit support, invalid action/limit combinations, optional target network namespace, and namespace permissions. `devlink_reload()` calls driver `reload_down()`, changes namespace if requested, refreshes driverinit params and sanity-checks object teardown for reinit, calls `reload_up()`, updates failure state, verifies actions performed, and increments reload stats.

Eswitch handlers read or update mode, inline mode, and encap mode through driver ops. Info handlers let drivers append serial numbers and fixed/stored/running versions, then append driver name. Flash update validates component support by replaying `info_get()` through a callback, requests firmware, sends begin/status/end notifications, and calls driver `flash_update()`. Selftest handlers report supported test IDs and run requested supported tests into a result nest.

## Dependencies
The file depends on generic netlink, firmware loading, network namespace lookup/permission helpers, device locks, devlink ops, devlink resources/params/rates, notification helpers from other devlink files, and internal netlink helpers from `devl_internal.h`.

## Integration Points
Drivers implement `struct devlink_ops` callbacks consumed here for reload, eswitch, info, flash, and selftests. Userspace reaches the code through devlink generic netlink commands. `core.c` calls notification helpers during registration and namespace teardown. Firmware updates integrate with the kernel firmware loader, and nested devlink state integrates with `core.c` relationship management.

## Risks
Reload is high risk because it crosses device locks, namespace changes, driver teardown/reinit, object-list invariants, and stats accounting. Flash update must avoid accepting unsupported component names and must always release firmware after driver use. Eswitch mode changes are guarded by rate checks because node rates can conflict with mode transitions. This source copy shows duplicated or malformed-looking lines in a few places, so compiler output is an important signal.

## Test/Build Signals
Tests should cover devlink get/dump, reload with unsupported and invalid action/limit combinations, namespace reload permission checks, reload stats, eswitch set/get with missing ops, info version emission, flash file-not-found and component validation, notification multicast, compatibility flash/version helpers, and selftest get/run result encoding.
