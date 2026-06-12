# Research: sources/linux/drivers/spmi/spmi.c

## Purpose
This file implements the generic Linux SPMI bus core. It registers the `spmi` bus type, manages SPMI controllers and child devices, exposes standard SPMI command helpers, and binds SPMI client drivers.

## Important APIs/Data Structures
The core operates on `struct spmi_controller`, `struct spmi_device`, and `struct spmi_driver`. Exported APIs include `spmi_controller_alloc()`, `spmi_controller_add()`, `spmi_controller_remove()`, `spmi_device_alloc()`, `spmi_device_add()`, `spmi_device_remove()`, `spmi_find_device_by_of_node()`, `__spmi_driver_register()`, register read/write helpers, extended read/write helpers, and reset/sleep/wakeup/shutdown command helpers.

## Control Flow
`spmi_init()` registers `spmi_bus_type` at postcore init and allows controllers to be added. A controller driver allocates a controller, fills command callbacks, and calls `spmi_controller_add()`, which registers the controller device and enumerates OF child nodes with valid two-cell `reg` properties. Client drivers bind through OF matching or device-name matching, then `spmi_drv_probe()` enables runtime PM before calling the driver probe. Command helpers validate address and length constraints, call the controller callback, and emit tracepoints for SPMI command/read/write operations.

## Dependencies
The file depends on the Linux device model, IDA allocation, OF device matching/enumeration, runtime PM, SPMI public headers, SPMI DT bindings, and `trace/events/spmi.h`.

## Integration Points
Controller drivers such as the Qualcomm PMIC arbiter register as SPMI controllers and provide `cmd`, `read_cmd`, and `write_cmd` callbacks. PMIC and power-management client drivers register as SPMI drivers and bind to child nodes under the controller. OF modalias uevents support module autoloading for SPMI clients.

## Risks
Controller registration before `spmi_init()` returns `-EAGAIN`, so initcall ordering matters. Child enumeration only accepts `reg` entries whose second cell is `SPMI_USID` and whose first cell is within `SPMI_MAX_SLAVE_ID`. Register helper limits are strict: base reads require 5-bit addresses, extended reads/writes cap lengths at 16 bytes, and long operations cap lengths at 8 bytes. Client probe failures must unwind runtime PM state correctly.

## Test/Build Signals
Build with `CONFIG_SPMI` and at least one SPMI controller. Useful checks include OF child enumeration, driver bind/unbind, runtime PM enable/disable during probe/remove, exported command helper parameter validation, tracepoint emission, controller remove unregistering children, and lookup by OF node.
