# Research: sources/linux/drivers/usb/typec/mux.c

## Purpose
`mux.c` implements the Type-C orientation switch and mode mux class support. It lets controller drivers find one or more graph-connected switch/mux devices and lets hardware drivers register switch or mux callbacks under the `typec_mux` class.

## Important APIs/Data Structures
- `struct typec_switch` aggregates up to `TYPEC_MUX_MAX_DEVS` switch devices.
- `struct typec_mux` aggregates up to `TYPEC_MUX_MAX_DEVS` mux devices.
- Registration APIs are `typec_switch_register()` and `typec_mux_register()`; lookup APIs are `fwnode_typec_switch_get()` and `fwnode_typec_mux_get()`.
- Set APIs are `typec_switch_set()` and `typec_mux_set()`, which fan out to all aggregated devices and ignore `-EOPNOTSUPP`.
- Driver-data helpers wrap `dev_set_drvdata()` and `dev_get_drvdata()`.

## Control Flow
- Lookup allocates an aggregate object, uses `fwnode_connection_find_matches()` to follow `orientation-switch` or `mode-switch` graph links, class-matches registered devices by fwnode, rejects duplicates, grabs module references, and returns the aggregate.
- Put releases module references, device references, and aggregate memory.
- Register initializes a device under `typec_mux_class`, sets fwnode/type/driver data, names it `<name>-switch` or `<name>-mux`, and adds it to the device model.
- Set iterates all devices and invokes their callbacks, stopping on errors other than unsupported operation.

## Dependencies
- Depends on driver core class devices, fwnode graph connection matching, module reference counting, mutex/list/slab utilities, and internal type definitions from `mux.h` and `class.h`.
- Uses fwnode properties `orientation-switch` and `mode-switch` to identify remote graph endpoints.

## Integration Points
- Hardware drivers in `drivers/usb/typec/mux/` register concrete switch/mux devices here.
- Type-C port and altmode core uses aggregate handles to update orientation and mode across board-level routing components.
- Retimer drivers may acquire downstream mux/switch handles and forward state after local programming.

## Risks
- The matching helpers call `to_typec_*_dev(dev)` during duplicate checks; they rely on `class_find_device()` returning a valid device when a match exists.
- Maximum fanout is fixed at three devices.
- Module ownership is taken from the parent driver; unusual parent/driver setups can affect reference safety.
- No rollback is attempted if one device succeeds and a later device fails during set.

## Test/Build Signals
- Built with the Type-C core and exports GPL symbols for mux drivers.
- Runtime validation includes `typec_mux` class devices, fwnode graph lookup deferral (`-EPROBE_DEFER`), fanout to multiple devices, and clean unregister/put behavior.
