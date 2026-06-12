# Research: sources/linux/drivers/thermal/intel/therm_throt.c

## Purpose
This file implements Intel x86 thermal interrupt setup and throttling event accounting. It handles core/package PROCHOT, power-limit, threshold, HWP, and HFI-related thermal interrupts, and exposes per-CPU counters through sysfs.

## Important APIs/Data Structures
`struct _thermal_state` tracks per-event counters, rate limiting, delayed work, throttle duration totals, and temperature samples. `struct thermal_state` groups core/package throttle, power-limit, and threshold state per CPU. Exported callback pointers allow platform threshold handlers, and `thermal_clear_package_intr_status()` clears core or package status bits.

## Control Flow
`intel_init_thermal()` validates APIC/ACPI/clock modulation support, handles BIOS SMI ownership, masks the thermal vector, initializes clear masks, enables core/package threshold and optional power-limit/HFI interrupts in MSRs, enables TM1, and marks thermal throttling enabled. CPU online initializes delayed work, calls `intel_hfi_online()`, unmasks APIC LVT thermal vector, and creates sysfs attributes. `intel_thermal_interrupt()` handles HWP, core thresholds, core throttling/power limit, package thresholds/throttling/power limit, and HFI update forwarding.

## Dependencies
The file depends on x86 APIC/MSR infrastructure, CPU hotplug, sysfs, thermal interrupt bit definitions, optional HFI, and architecture thermal status macros.

## Integration Points
`x86_pkg_temp_thermal.c` registers package threshold callback pointers. `intel_hfi.c` is initialized and called from this path. Other platform code can set `platform_thermal_notify` for core thresholds.

## Risks
Thermal interrupt ownership may remain with SMI firmware, in which case this code does not install active handling. Power-limit interrupts require the `int_pln_enable` boot parameter. Rate-limited delayed work must be canceled on CPU offline to avoid stale per-CPU work.

## Test/Build Signals
Runtime signals include `CPU0: Thermal monitoring enabled`, per-CPU `thermal_throttle` sysfs files, increasing throttle counters under thermal/power events, package temperature callbacks firing, and HFI processing when supported.
