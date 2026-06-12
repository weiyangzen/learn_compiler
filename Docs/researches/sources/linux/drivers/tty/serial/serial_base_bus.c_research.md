# Research: sources/linux/drivers/tty/serial/serial_base_bus.c

## Purpose
`serial_base_bus.c` implements the private `serial-base` bus used by serial core to model serial controllers and per-port child devices. It registers the bus, creates/removes controller and port devices, assigns port IDs, and optionally maps preferred console strings to registered serial ports.

## Important APIs/Data Structures
- Static `bus_type serial_base_bus_type` named `"serial-base"` with a match function for `"ctrl"` and `"port"` drivers.
- Static device types `serial_ctrl_type` and `serial_port_type`.
- `serial_base_driver_register()` and `_unregister()` attach internal drivers to the serial-base bus.
- `serial_base_ctrl_add()`/`serial_base_ctrl_device_remove()` manage controller devices.
- `serial_base_port_add()`/`serial_base_port_device_remove()` manage child port devices and controller-local IDA allocations.
- `serial_base_initialized` gates use before `arch_initcall()`.

## Control Flow
- `arch_initcall(serial_base_init)` registers the bus, then registers the controller and port internal drivers, then marks the bus initialized.
- Device creation initializes embedded device fields, copies the parent firmware node, sets names as `physdev:ctrl` or `physdev:ctrl.port`, and calls `device_add()`.
- Controller removal deletes the device and drops its reference; port removal also frees the allocated port ID from the controller IDA.
- Module exit unregisters the port driver, controller driver, and bus.

## Dependencies
- Uses device core, bus/driver APIs, IDA, fwnode/property helpers, serial core types, allocation helpers, and `serial_base.h`.
- The console matching helper depends on `CONFIG_SERIAL_CORE_CONSOLE` and `match_devname_and_update_preferred_console()`.

## Integration Points
- `serial_core_register_port()` calls controller/port add helpers before tty device registration.
- `serial_port.c` and `serial_ctrl.c` register the internal `"port"` and `"ctrl"` drivers on this bus.
- Preferred console integration supports command-line device names of the form `physical-device:ctrl.port`.

## Risks
- Calls to `uart_add_one_port()` before `serial_base_init()` get `-EPROBE_DEFER`; callers must tolerate deferred registration.
- `port->port_id` has dual meaning: zero means automatic unless a driver explicitly sets a nonzero ID.
- The bus reuses the physical device firmware node; reference handling through `device_set_node()` and release callbacks must remain balanced.
- Controller removal only occurs when no matching port remains; stale state in `port->dev`/`ctrl_id` would prevent cleanup.

## Test/Build Signals
- Build signal is serial core compiling with the arch initcall path.
- Runtime signals include a registered `serial-base` bus, `"ctrl"` and `"port"` internal drivers, device names matching `dev:ctrl.port`, and successful removal without leaked IDA IDs.
