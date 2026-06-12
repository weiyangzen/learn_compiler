# Research: sources/linux/drivers/thermal/intel/intel_soc_dts_iosf.c

## Purpose
This file is a reusable IOSF sideband implementation for Intel SoC digital thermal sensors. It creates two thermal zones, handles programmable trip thresholds, and processes threshold interrupts.

## Important APIs/Data Structures
The exported APIs are `intel_soc_dts_iosf_init()`, `intel_soc_dts_iosf_exit()`, and `intel_soc_dts_iosf_interrupt_handler()`. Shared state is `struct intel_soc_dts_sensors`, with two `intel_soc_dts_sensor_entry` objects. Registers include enable, temperature, programmable trip point/status/control, and threshold event registers.

## Control Flow
Init verifies IOSF availability and gets TjMax from Intel TCC, allocates sensor state, initializes locks, creates trip arrays, resets/programs two threshold slots, and registers `soc_dts0` and `soc_dts1`. Temperature reads decode per-sensor bytes from the DTS temperature register and subtract from TjMax. Trip writes validate against TjMax, update PTPS, enable/disable threshold control bits, and configure interrupt enable bits based on APIC or MSI mode with rollback on failure. Interrupt handling deasserts APIC, reads sticky status, clears it, and updates both zones.

## Dependencies
The implementation depends on IOSF MBI, Intel TCC for TjMax, the thermal core, and locking primitives.

## Integration Points
It is used by `intel_soc_dts_thermal.c` for Bay Trail APIC interrupts and by legacy processor thermal PCI code for Braswell MSI auxiliary sensors.

## Risks
Only two sensors and two OSPM trips are supported. Error rollback writes PTMC in multiple recovery paths and assumes firmware-compatible register semantics. Existing BIOS-programmed threshold bytes make corresponding trips read-only.

## Test/Build Signals
Runtime signals include `soc_dts0` and `soc_dts1` thermal zones, valid TjMax-based temperatures, writable passive trips when firmware has not claimed them, and zone updates after APIC/MSI threshold interrupts.
