# Research: sources/linux/include/linux/ulpi/driver.h

## Purpose
This header defines the ULPI PHY device and driver model interface used by USB controller drivers that communicate with ULPI transceivers.

## Important APIs/Data Structures
`struct ulpi` embeds `struct device`, a `struct ulpi_device_id`, and register access ops. `struct ulpi_driver` provides `id_table`, `probe`, `remove`, and `device_driver`. Helpers include `to_ulpi_dev`, drvdata accessors, `ulpi_register_driver`, `ulpi_unregister_driver`, `module_ulpi_driver`, `ulpi_read`, and `ulpi_write`.

## Control Flow
Drivers register a ULPI driver with module ownership, match against IDs, probe a `struct ulpi`, store private state, and perform register I/O through `ulpi_read`/`ulpi_write`.

## Dependencies
It depends on module device tables and the Linux device model. It references `struct ulpi_ops` from the ULPI interface layer.

## Integration Points
USB PHY drivers and controller glue use this header to bind transceiver-specific code to ULPI bus devices.

## Risks
Incorrect register access ops can affect PHY reset, speed, and OTG behavior. Driver data lifetime follows the embedded `struct device`.

## Test/Build Signals
Build signals are ULPI PHY driver registration and module alias generation. Runtime signals are probe/remove paths and successful ULPI register reads.
