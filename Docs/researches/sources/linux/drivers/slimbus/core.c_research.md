# Research: sources/linux/drivers/slimbus/core.c

## Purpose
Implements the SLIMbus bus core: bus registration, client driver registration, controller registration, device creation from device tree or enumeration reports, logical address assignment, device status updates, and controller teardown.

## Important APIs/Data Structures
Key global is `ctrl_ida`. Exported APIs include `slimbus_bus`, `__slim_driver_register`, `slim_driver_unregister`, `slim_register_controller`, `slim_unregister_controller`, `slim_report_absent`, `slim_get_device`, `of_slim_get_device`, `slim_device_report_present`, and `slim_get_logical_addr`. Internal helpers include `slim_match`, `slim_device_probe`, `slim_add_device`, `of_register_slim_devices`, and `slim_device_alloc_laddr`.

## Control Flow
Postcore init registers the `slimbus` bus. Client drivers register with an OF table or SLIMbus id table plus probe callback. Controller registration allocates a controller id, initializes address and transaction allocators/locks/scheduler state, sets clock gear defaults, and registers OF-described children. Device probe calls the client probe, then obtains or assigns a logical address and marks the device up. Enumeration reports call `slim_get_device`, allocate or reuse a device, assign a logical address when needed, and runtime-PM put the controller. Absent reports invalidate logical addresses and mark devices down.

## Dependencies
Depends on Linux bus/device model, OF matching, IDA/IDR, PM runtime, SLIMbus public/internal headers, controller callbacks `get_laddr`/`set_laddr`, and scheduler state embedded in `struct slim_controller`.

## Integration Points
SLIMbus controller drivers call `slim_register_controller` and report present/absent devices. Client drivers bind through `slimbus_bus` and use logical-address APIs. Device tree children use compatible strings of the form `slim<manf>,<prod>` plus two-cell `reg`.

## Risks
Probe defers if logical address assignment fails after client probe. Logical address ownership differs depending on whether the controller supplies `get_laddr`. Runtime PM state must be active during report-present. Device references from `slim_get_device`/`of_slim_get_device` must be released by callers.

## Test/Build Signals
Build with `CONFIG_SLIMBUS`. Runtime tests should cover bus registration, client driver match by OF and id table, controller register/unregister, OF child parsing failures, report-present address allocation, absent status transitions, logical address callbacks, and PM runtime error paths.
