# Research: sources/linux/drivers/tty/serdev/core.c

## Purpose
Implements the serdev bus core for devices attached to serial controllers. It provides device/controller allocation, registration, client driver binding, synchronous and asynchronous I/O helpers, OF/ACPI enumeration, runtime PM handoff, and bus lifecycle.

## Important APIs/Data Structures
Key objects are `struct serdev_device`, `struct serdev_controller`, `serdev_bus_type`, `serdev_device_type`, and `serdev_ctrl_type`. Exported APIs include `serdev_device_add/remove/open/close/write/write_buf/write_flush`, baud/flow/parity/modem/break helpers, `serdev_device_alloc()`, `serdev_controller_alloc/add/remove()`, `of_find_serdev_controller_by_node()`, `serdev_acpi_get_uart_resource()`, and `__serdev_device_driver_register()`.

## Control Flow
`postcore_initcall(serdev_init)` registers the `serial` bus before serial drivers appear. Controller providers allocate a controller, set ops, and call `serdev_controller_add()`, which adds the device and enumerates children from OF or ACPI. Client drivers register on the bus and are matched by ACPI or OF modaliases. Synchronous writes loop through controller `write_buf()` and wait on `write_comp`, which controller backends complete via `serdev_device_write_wakeup()`.

## Dependencies
Depends on driver core, PM domains/runtime PM, OF graph/device matching, ACPI UARTSerialBus resources, IDA allocation, completions, and x86 Apple quirks for ACPI fallback.

## Integration Points
Controller backends such as `serdev-ttyport.c` provide `struct serdev_controller_ops`. Client device drivers bind through `struct serdev_device_driver`. Device enumeration consumes child DT nodes or ACPI devices whose UARTSerialBus resource points at the controller host.

## Risks
Only one slave device per controller is supported, enforced by `ctrl->serdev`. Enumeration returns `-ENODEV` when neither OF nor ACPI registers a device, except connector graph cases. ACPI scanning is broad and relies on blacklists and quirks. Synchronous writes require a client `write_wakeup` callback or they fail.

## Test/Build Signals
Build with `CONFIG_SERIAL_DEV_BUS`. Runtime signals include `serial<N>` controller devices, OF/ACPI child serdev creation, modalias uevents, client probe/remove/shutdown callbacks, write timeout behavior, and balanced runtime PM on open/close.
