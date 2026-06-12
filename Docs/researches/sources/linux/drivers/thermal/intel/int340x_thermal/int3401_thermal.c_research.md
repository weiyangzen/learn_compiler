# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int3401_thermal.c

## Purpose
This INT3401 driver binds the ACPI processor thermal reporting device and delegates implementation to the shared processor thermal device helpers.

## Important APIs/Data Structures
The file declares ACPI ID `INT3401` and uses `struct proc_thermal_device` from `processor_thermal_device.h`. The main calls are `proc_thermal_add()`, `proc_thermal_remove()`, `proc_thermal_suspend()`, and `proc_thermal_resume()`.

## Control Flow
Probe allocates `struct proc_thermal_device`, calls `proc_thermal_add()` with the platform device, and stores the result as driver data. Remove calls `proc_thermal_remove()`. PM callbacks delegate suspend/resume to processor thermal helpers when power management is enabled.

## Dependencies
It depends on ACPI platform matching, thermal headers, the local INT340x thermal zone header, and processor thermal device helper implementation built elsewhere in the INT340x directory.

## Integration Points
It binds ACPI HID `INT3401` and forms part of the INT340x slave-device set associated with the INT3400 master.

## Risks
The file is thin, so most behavior and risk lives in the processor thermal helpers. Allocation/probe failure must avoid leaving partial platform driver data. PM callbacks are compiled out when `CONFIG_PM` is disabled.

## Test/Build Signals
Build with `CONFIG_INT340X_THERMAL`. Runtime signals include binding to INT3401 ACPI devices, successful `proc_thermal_add()` setup, and clean suspend/resume delegation on systems with PM enabled.
