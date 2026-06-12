# Research: sources/linux/drivers/thermal/intel/x86_pkg_temp_thermal.c

## Purpose
This driver exposes x86 package temperature sensors as thermal zones and handles package thermal threshold interrupts. It registers one zone per logical die/package and provides two writable passive trip points backed by package thermal interrupt MSR thresholds.

## Important APIs/Data Structures
`struct zone_device` stores the representative CPU, work state, saved package thermal interrupt MSR, thermal zone, and package CPU mask. Global `zones[]` indexes by logical die ID. The driver registers `platform_thermal_package_notify` and `platform_thermal_package_rate_control` callbacks declared in `thermal_interrupt.h`.

## Control Flow
Module init checks for Intel package thermal status support, allocates `zones[]`, registers CPU hotplug callbacks, installs package threshold callbacks, and creates debugfs counters. CPU online creates a zone if the package is new, initializes trips from existing MSR threshold fields, registers `x86_pkg_temp`, saves the package interrupt MSR, and records the CPU mask. Setting trip temperature converts millicelsius to TjMax-relative threshold encoding and enables/disables the matching interrupt bit. Package threshold interrupt callback disables threshold interrupts, schedules delayed work once per package, and the work clears status, re-enables interrupts, and updates the thermal zone.

## Dependencies
The driver depends on Intel TCC helpers, x86 package thermal MSRs, CPU topology and hotplug, thermal core, debugfs, and the Intel thermal interrupt callback contract.

## Integration Points
`therm_throt.c` calls the package notify callback from the package thermal interrupt path. Thermal governors and user space interact with the `x86_pkg_temp` zones and their writable passive trips.

## Risks
Work and hotplug are synchronized with both raw spinlock and mutex; teardown must preserve the ordering to avoid updates after zone unregister. Threshold notifications are deliberately delayed by `notify_delay_ms`, which can hide rapid repeated events. A representative CPU per package is retargeted during hotplug.

## Test/Build Signals
Runtime signals include `x86_pkg_temp` thermal zones, two writable trips when CPUID reports thresholds, debugfs counters `pkg_thres_interrupt` and `pkg_thres_work`, delayed zone updates after package threshold interrupts, and restoration of package interrupt MSRs when the last CPU in a package goes offline.
