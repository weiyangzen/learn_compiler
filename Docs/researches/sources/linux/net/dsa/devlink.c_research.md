# Research: sources/linux/net/dsa/devlink.c

## Purpose
This file adapts DSA switch and port objects to the devlink API. It exposes switch information, shared buffer operations, parameters, resources, regions, and devlink ports while dispatching implementation details to per-switch DSA driver operations.

## Important APIs and Data Structures
`static const struct devlink_ops dsa_devlink_ops` maps devlink callbacks to DSA wrappers. Exported helper APIs include `dsa_devlink_param_get()`, `dsa_devlink_param_set()`, parameter registration helpers, resource registration and occupancy helpers, region creation/destruction helpers, `dsa_port_devlink_setup()`, `dsa_port_devlink_teardown()`, `dsa_switch_devlink_register()`, `dsa_switch_devlink_unregister()`, `dsa_switch_devlink_alloc()`, and `dsa_switch_devlink_free()`.

The private devlink area stores a `struct dsa_devlink_priv` that links a `struct devlink` back to `struct dsa_switch`.

## Control Flow
Most devlink operations translate the `devlink` or `devlink_port` back into a DSA switch and port index, check whether the switch driver implements the relevant operation, and either call it or return `-EOPNOTSUPP`.

`dsa_switch_devlink_alloc()` creates the devlink instance before switch setup so setup code can register devlink resources. `dsa_port_devlink_setup()` initializes a devlink port, optionally calls `ds->ops->port_setup`, fills physical switch ID and port flavor based on DSA port type, and registers the devlink port. Teardown unregisters the port, calls optional `port_teardown`, and finalizes the devlink port. Switch registration/unregistration wraps `devlink_register()` and `devlink_unregister()`.

## Dependencies
The file depends on `<net/dsa.h>`, `<net/devlink.h>`, DSA conversion helpers such as `dsa_devlink_to_ds()` and `dsa_devlink_port_to_port()`, and optional switch-driver `ds->ops` callbacks.

## Integration Points
`dsa.c` allocates and registers devlink around switch setup/teardown. Switch drivers call exported parameter/resource/region helpers rather than direct devlink functions. User space observes DSA switches and ports through devlink.

## Risks
Devlink port setup calls the driver `port_setup` before registering the port and must call `port_teardown` on registration failure. Missing driver ops correctly return `-EOPNOTSUPP`, but user space may see partial feature support depending on switch capabilities. Resource/occupancy helpers take `devl_lock()` internally; callers must avoid lock-order inversions with other DSA locks.

## Test and Build Signals
Build requires `NET_DEVLINK`, selected by `NET_DSA`. Runtime signals include visible devlink devices and ports for DSA switches, correct port flavors, successful driver-specific info/resource/region operations, and clean registration/unregistration during switch probe/remove.
