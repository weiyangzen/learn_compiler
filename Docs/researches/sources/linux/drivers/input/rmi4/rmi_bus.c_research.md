# Research: sources/linux/drivers/input/rmi4/rmi_bus.c

## Purpose

This file implements the RMI4 bus glue: debug logging, physical transport-device registration, function-device registration, function-handler driver registration, IRQ-domain setup for function interrupts, OF child matching, and module init/exit for the bus and physical driver.

## Important APIs/Data Structures

- Exported APIs include `rmi_dbg()`, `rmi_is_physical_device()`, `rmi_register_transport_device()`, `rmi_unregister_transport_device()`, `rmi_is_function_device()`, `rmi_register_function()`, `rmi_unregister_function()`, `__rmi_register_function_handler()`, `rmi_unregister_function_handler()`, and `rmi_of_property_read_u32()`.
- `rmi_device_type` and `rmi_function_type` identify physical RMI devices and function child devices.
- `rmi_irq_chip` and `rmi_create_function_irq()` provide nested IRQs for function interrupt sources.
- `rmi_bus_type` matches physical RMI devices to the physical driver and function devices to function handlers.
- `fn_handlers[]` statically lists function handlers compiled into the core.

## Control Flow

- Module init registers the RMI bus, registers the physical driver, then registers all compiled function handlers.
- A transport driver calls `rmi_register_transport_device()`, which initializes the `rmi_device`, assigns bus/type/parent data, and registers it on `rmi_bus_type`.
- The physical RMI driver later scans the device and calls `rmi_register_function()` for each discovered function; this creates IRQ mappings, probes OF child data, and registers the function device.
- Function-device probe calls the selected handler's `probe()` callback, and remove calls the handler's `remove()` callback.
- Module exit unregisters function handlers, the physical driver, and the bus in reverse order.

## Dependencies

- Depends on driver core bus/device APIs, IRQ domains/nested IRQ helpers, OF child nodes, module parameters, and RMI declarations from `rmi_bus.h`/`rmi_driver.h`.
- The function-handler array depends on Kconfig-selected handler symbols linked by the Makefile.
- Uses `debug_flags` module parameter to gate `rmi_dbg()` output.

## Integration Points

- Physical transports such as I2C/SPI/SMBus register their `struct rmi_transport_dev` here.
- The physical driver in `rmi_driver.c` binds to physical RMI devices through this bus.
- Function handlers such as F01 bind to child `struct rmi_function` devices through this bus.
- OF matching lets per-function child nodes customize function behavior.

## Risks

- Bus matching must distinguish physical devices from function devices; a mismatch prevents probe or binds the wrong driver type.
- Function IRQ creation depends on correct interrupt counts and IRQ position values discovered by the physical driver.
- Handler registration order and cleanup order matter during partial init failures.
- Static handler lists must stay consistent with Kconfig/Makefile objects.

## Test/Build Signals

- Build signal: selected handler symbols resolve and `rmi_bus_type` registers successfully.
- Probe signal: transport devices appear on the RMI bus and function devices bind to matching handlers by function number.
- IRQ signal: function handlers receive mapped interrupts for their declared IRQ sources.
- Debug signal: `debug_flags` enables RMI-specific log output through `rmi_dbg()`.
