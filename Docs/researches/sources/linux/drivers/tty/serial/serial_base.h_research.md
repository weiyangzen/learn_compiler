# Research: sources/linux/drivers/tty/serial/serial_base.h

## Purpose
`serial_base.h` is the private header for the serial core's internal `serial-base` bus. It defines controller and port device wrappers and declares helper functions used by serial core, controller driver, port driver, and bus layer.

## Important APIs/Data Structures
- `struct serial_ctrl_device` embeds `struct device` and an IDA for child port IDs.
- `struct serial_port_device` embeds `struct device`, points back to `uart_port`, and tracks whether TX is enabled.
- `to_serial_base_ctrl_device()` and `to_serial_base_port_device()` convert embedded devices back to wrappers.
- Declarations cover bus driver registration, controller/port add/remove, port startup/shutdown, and serial-core register/unregister wrappers.
- `serial_base_match_and_update_preferred_console()` is available only with `CONFIG_SERIAL_CORE_CONSOLE`; otherwise it is an inline no-op.

## Control Flow
- `serial_core.c` calls `serial_core_register_port()`/`serial_core_unregister_port()`, which use bus-layer add/remove functions declared here.
- `serial_port.c` exports `uart_add_one_port()` and `uart_remove_one_port()` by delegating to `serial_ctrl_register_port()` and `serial_ctrl_unregister_port()`.
- `serial_base_bus.c` initializes the bus and drivers through the init/exit declarations.

## Dependencies
- Forward-declares UART, device, and driver structures; actual definitions are supplied by C files.
- Depends on serial core internal conventions: `uart_port` contains `port_dev`, `ctrl_id`, and `port_id` fields used by implementations.

## Integration Points
- Private include for `serial_core.c`, `serial_base_bus.c`, `serial_ctrl.c`, and `serial_port.c`.
- Creates the boundary between legacy UART core registration and newer serial-base device hierarchy.

## Risks
- It is private but not self-contained; including it without the expected kernel headers would fail.
- Controller and port wrapper lifetime rules are split across C files, so misuse of add/remove declarations can leak devices or IDA entries.
- Inline console fallback must preserve behavior when console support is disabled.

## Test/Build Signals
- Validated by building serial core with and without `CONFIG_SERIAL_CORE_CONSOLE`.
- Runtime validation is visible as `serial-base` controller/port devices being created for UART ports.
