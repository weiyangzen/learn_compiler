# Research: sources/linux/net/devlink/param.c

## Purpose
`param.c` implements devlink device parameter registration, validation, netlink get/set handling, notification, and driverinit value staging. It lets drivers expose typed configuration parameters through devlink while preserving generic parameter naming rules and configuration mode semantics.

## Important APIs/Data Structures
- `devlink_param_generic[]` is the built-in table of generic parameter ids, names, and types.
- `struct devlink_param_item` instances are stored in `devlink->params` xarray by parameter id.
- `union devlink_param_value` carries typed values for `u8`, `u16`, `u32`, `u64`, string, and bool parameters.
- Driver callbacks on `struct devlink_param` include `get`, `set`, `get_default`, `reset_default`, and `validate`.
- Exported APIs include `devl_params_register()`, `devlink_params_register()`, `devl_params_unregister()`, `devlink_params_unregister()`, `devl_param_driverinit_value_get()`, `devl_param_driverinit_value_set()`, and `devl_param_value_changed()`.
- Netlink handlers include `devlink_nl_param_get_doit()`, `devlink_nl_param_get_dumpit()`, and `devlink_nl_param_set_doit()`. Port parameter handlers currently return unsupported errors.

## Control Flow
Registration verifies each parameter, allocates a `devlink_param_item`, inserts it into `devlink->params`, and emits a `DEVLINK_CMD_PARAM_NEW` notification. Failure rolls back already registered parameters. Unregistration emits `DEVLINK_CMD_PARAM_DEL`, erases the xarray entry, and frees the item.

Netlink get finds a parameter by name, gathers values for all supported configuration modes, and builds nested parameter/value attributes. Runtime modes call driver `get` and optional `get_default`; driverinit mode reads cached current, new, and default values from the item. Dump iterates the xarray and skips parameters that return `-EOPNOTSUPP`.

Netlink set checks parameter name, type, value, optional validation callback, and requested configuration mode. For `DEVLINK_PARAM_CMODE_DRIVERINIT`, it stages `driverinit_value_new` and marks it valid. For other modes, it invokes driver `set` or `reset_default`. Successful changes notify user space.

`devlink_params_driverinit_load_new()` promotes staged driverinit values to active values after reload-style application.

## Dependencies
- Includes `devl_internal.h`, which supplies devlink internals, locking helpers, xarray fields, netlink helpers, and notification helpers.
- Uses Generic Netlink helpers such as `nla_put_*`, `GENL_REQ_ATTR_CHECK`, `genlmsg_put`, and `genlmsg_reply`.
- Relies on `uapi/linux/devlink.h` parameter ids, names, types, and configuration modes.
- Depends on driver-provided `struct devlink_param` metadata and callbacks.

## Integration Points
- The generated ops table routes `DEVLINK_CMD_PARAM_GET` and `DEVLINK_CMD_PARAM_SET` here.
- Reload logic consumes staged driverinit values via `devl_param_driverinit_value_get()` and `devlink_params_driverinit_load_new()`.
- Drivers call registration and value-change APIs to expose or update parameters.
- Notifications participate in devlink register/unregister replay through `devlink_params_notify_register()` and `devlink_params_notify_unregister()`.

## Risks
- Generic parameter verification depends on id-to-array-index alignment; an incorrect generic id/name pair is rejected or warned.
- Driver parameters must not reuse generic names or generic id range.
- Bool parameters are encoded specially: defaults use u8 so false can be distinguished from absence, while normal bool values use flags.
- String parsing requires NUL termination and maximum length; malformed netlink payloads are rejected.
- Driverinit access has documented lockless assumptions; drivers that cannot satisfy them must hold `devlink->lock`.
- Port params are explicitly unsupported here, so callers expecting per-port params will get errors.

## Test/Build Signals
- Build signals include exported symbol resolution and no type mismatches for parameter callbacks.
- Netlink tests should cover param get/dump, type mismatch rejection, missing cmode rejection, reset default, bool false/default encoding, and driverinit staging.
- Driver tests should verify registration rollback on duplicate ids/names and that reload applies staged driverinit values.
