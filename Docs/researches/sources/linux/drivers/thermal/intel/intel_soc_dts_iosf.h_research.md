# Research: sources/linux/drivers/thermal/intel/intel_soc_dts_iosf.h

## Purpose
This header defines the shared IOSF SoC DTS interface and data structures used by Intel SoC DTS modules and processor thermal PCI auxiliary sensor support.

## Important APIs/Data Structures
It defines `SOC_MAX_DTS_SENSORS` as two and `SOC_MAX_DTS_TRIPS` as two. `enum intel_soc_dts_interrupt_type` selects none, APIC, MSI, SCI, or SMI interrupt wiring. `struct intel_soc_dts_sensor_entry` stores a sensor ID, saved enable state, thermal zone pointer, and parent sensor collection. `struct intel_soc_dts_sensors` stores TjMax, interrupt/update locks, interrupt type, and the two sensor entries.

## Control Flow
There is no runtime flow in the header. Users call `intel_soc_dts_iosf_init()` with interrupt type and critical-trip policy, pass interrupts to `intel_soc_dts_iosf_interrupt_handler()`, and call `intel_soc_dts_iosf_exit()` during teardown.

## Dependencies
The header depends on Linux thermal types and is implemented by `intel_soc_dts_iosf.c`.

## Integration Points
`intel_soc_dts_thermal.c` and `processor_thermal_device_pci_legacy.c` include this header to create and service SoC DTS thermal zones.

## Risks
Fixed sensor/trip counts reflect current hardware assumptions. Callers must match interrupt type to their actual IRQ programming path.

## Test/Build Signals
Build validation includes both standalone SoC DTS and processor thermal PCI users. Runtime behavior is visible through the thermal zones and interrupt handling implemented by the C file.
