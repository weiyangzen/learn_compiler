# Research: sources/linux/drivers/thermal/intel/intel_tcc_cooling.c

## Purpose
This module registers a thermal cooling device that throttles the processor by programming the TCC offset MSR. Increasing the cooling state increases the offset below TjMax.

## Important APIs/Data Structures
The cooling ops call `intel_tcc_get_offset_mask()`, `intel_tcc_get_offset()`, and `intel_tcc_set_offset()`. CPU IDs select supported Intel client/server models. MSR platform info bit 30 indicates programmable TCC, and temperature target bit 31 indicates lock.

## Control Flow
Module init checks CPU model, verifies programmable TCC via `MSR_PLATFORM_INFO`, rejects locked `MSR_IA32_TEMPERATURE_TARGET`, and registers cooling device `TCC Offset`. Cooling get-max returns the offset mask, get-cur reads current offset, and set-cur writes the requested offset. Exit unregisters the cooling device.

## Dependencies
The file depends on the Intel TCC library, x86 MSR access, CPU model matching, and thermal cooling-device core.

## Integration Points
Thermal governors can bind the `TCC Offset` cooling device to zones to lower the effective throttling temperature. Processor thermal sysfs also exposes TCC offset directly through the shared TCC library.

## Risks
The cooling device is unavailable if firmware locks TCC offset or the CPU does not advertise programmable TCC. The cooling state unit is degrees Celsius offset, not power or percentage.

## Test/Build Signals
Runtime signals include a log line for programmable TCC detection, a registered `TCC Offset` cooling device, max state matching the model mask, and state writes reflected in `intel_tcc_get_offset()`.
