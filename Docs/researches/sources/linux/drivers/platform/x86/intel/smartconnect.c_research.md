# Research: sources/linux/drivers/platform/x86/intel/smartconnect.c

## Purpose
Disables Intel Smart Connect through ACPI when firmware reports it is enabled.

## Important APIs/Data Structures
The driver has one probe function, an ACPI id table for `INT33A0`, and a platform driver named `intel_smart_connect`. It uses ACPI methods `GAOS` to read status and `SAOS` to set OS control.

## Control Flow
Probe evaluates `GAOS`. If bit 0 is set, it logs that Smart Connect is being disabled and executes `SAOS` with argument `0`. Probe returns success after the attempt unless `GAOS` itself fails.

## Dependencies
Uses ACPI handles and method calls, platform driver matching, and module platform-driver registration.

## Integration Points
The driver exists for ACPI-described systems that expose Intel Smart Connect control as `INT33A0`. It does not expose sysfs or exported symbols; integration is the side effect of invoking firmware during probe.

## Risks
`SAOS` failure is not propagated after logging the intent, so user-visible success may not mean the firmware state changed. There is no remove path because the driver only performs a one-time disable operation.

## Test/Build Signals
Build is covered by the platform driver module. Runtime signals are successful binding to `INT33A0`, optional `Disabling Intel Smart Connect` log, and `-EINVAL` if `GAOS` cannot be evaluated.
