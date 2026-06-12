# Research: sources/linux/include/linux/spmi.h

## Purpose
This header defines the SPMI bus API for System Power Management Interface devices, controllers, drivers, command opcodes, and register access helpers.

## Important APIs/Data Structures
Important data structures are `spmi_device`, `spmi_controller`, and `spmi_driver`. APIs include `spmi_device_alloc()`, `spmi_device_add()`, `spmi_device_remove()`, `spmi_controller_alloc()`, `spmi_controller_add()`, managed controller helpers, `__spmi_driver_register()`, `spmi_driver_unregister()`, `spmi_find_device_by_of_node()`, register read/write helpers, and command helpers such as `spmi_command_reset()`, `spmi_command_sleep()`, `spmi_command_wakeup()`, and `spmi_command_shutdown()`.

## Control Flow
Controller drivers allocate and register a controller with read/write command callbacks. SPMI devices are allocated under a controller and matched to `spmi_driver` instances through the driver core. Register helper calls translate to the controller's `cmd`, `read_cmd`, or `write_cmd` operations using the defined SPMI command opcodes.

## Dependencies
It depends on the device model, module ownership, OF device-node matching, `err.h`, mutexes, IDs from `mod_devicetable`, and fixed-width integer types.

## Integration Points
This file connects power-management peripheral drivers to SPMI controller drivers and to the Linux device-driver core. Devm helpers integrate controller lifetime with parent-device lifetime.

## Risks
Risks include invalid slave IDs, controller callbacks that do not implement all command widths, driver-data misuse through embedded `struct device`, and command/register length mismatches.

## Test/Build Signals
Signals include SPMI controller probe/remove, OF matching, managed-controller cleanup, register read/write tests for normal and extended commands, and error-path tests for unavailable bus operations.
