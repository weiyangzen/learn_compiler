# Research: sources/linux/drivers/thermal/intel/intel_quark_dts_thermal.c

## Purpose
This module exposes the Intel Quark X1000 digital thermal sensor through a Linux thermal zone. It reads and programs DTS state through IOSF sideband registers and supports hot and critical trips.

## Important APIs/Data Structures
`struct soc_sensor_entry` tracks whether DTS registers are locked, saved PTPS and enable register values, and the thermal zone. Key registers include enable, temperature, programmable trip points, and lock. The zone has two trips: critical and hot.

## Control Flow
Init checks CPU model and IOSF availability, then allocates the DTS object. Allocation reads lock state, stores original registers if writable, builds trip definitions from current PTPS values, registers `quark_dts`, enables the zone, and leaves polling enabled with a module-param delay. Temperature reads decode an 8-bit value offset by 50C. Trip writes clamp to a safe threshold, apply the 50C base offset, and update the PTPS field. Mode changes enable or disable DTS if registers are not locked. Exit restores saved registers when writable and unregisters the zone.

## Dependencies
The driver depends on Quark IOSF MBI access, x86 CPU model matching, thermal core, and module parameters.

## Integration Points
It is a standalone module for Intel Quark X1000 and does not share the newer `intel_soc_dts_iosf` abstraction, though it follows a similar design.

## Risks
Locked DTS registers prevent enable/disable and writable trip changes. The safe trip clamp is based on BIOS-observed behavior rather than a documented limit. Temperatures are returned in degrees Celsius rather than millicelsius in the local calculations before thermal core usage should be reviewed carefully.

## Test/Build Signals
Runtime signals include successful load only on Quark X1000 with IOSF, a `quark_dts` thermal zone with two trips, writable trips only when unlocked, and register restoration on unload.
