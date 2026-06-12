# Research: sources/linux/drivers/thermal/intel/intel_soc_dts_thermal.c

## Purpose
This module is the standalone Intel SoC DTS thermal driver for Bay Trail-class Atom systems. It wires the generic IOSF SoC DTS implementation to a fixed APIC/GSI threshold interrupt.

## Important APIs/Data Structures
The module parameter `crit_offset` controls the critical trip offset from TjMax, defaulting to 5000 millicelsius. Global state stores the GSI, Linux IRQ, and `struct intel_soc_dts_sensors *`. The CPU match table maps Silvermont Atom to GSI 86.

## Control Flow
Module init checks the CPU match table, initializes IOSF DTS sensors with APIC interrupt mode and a critical trip, registers the GSI if present, and requests a threaded IRQ. The IRQ thread calls `intel_soc_dts_iosf_interrupt_handler()`. Request IRQ failure is warned but not fatal so polling users still work. Exit frees the IRQ, unregisters the GSI, and exits the IOSF DTS sensors.

## Dependencies
The file depends on ACPI GSI registration, x86 CPU model matching, interrupts, and `intel_soc_dts_iosf`.

## Integration Points
It is a thin platform glue layer over `intel_soc_dts_iosf.c`, providing CPU detection and APIC interrupt binding for Bay Trail.

## Risks
The fixed GSI must match firmware defaults and IRQ trigger flags. If IRQ request fails, thermal zones still exist but notification becomes polling-dependent. Critical trip temperature is derived from TjMax minus a user-tunable offset.

## Test/Build Signals
Runtime signals include successful module load on Silvermont Atom, `soc_dts0/1` zones, registered IRQ for GSI 86 when available, and zone updates from the threaded IRQ handler.
