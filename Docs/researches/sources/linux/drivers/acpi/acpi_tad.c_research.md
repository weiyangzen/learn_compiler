# Research: sources/linux/drivers/acpi/acpi_tad.c

## Purpose
This file implements the ACPI Time and Alarm Device (TAD) driver. It exposes firmware-managed alarm timers and optional real-time clock functionality through sysfs and, when enabled, the RTC class.

## Important APIs/Data Structures
`struct acpi_tad_driver_data` holds the firmware capability mask. `struct acpi_tad_rt` is the packed on-wire representation for `_GRT` and `_SRT`. Core routines include `acpi_tad_set_real_time()`, `acpi_tad_get_real_time()`, `__acpi_tad_wake_set()`, `__acpi_tad_wake_read()`, the sysfs attribute handlers for AC/DC alarms, policies, statuses, and time, the RTC callbacks, `acpi_tad_probe()`, and `acpi_tad_remove()`. The ACPI match table is `ACPI000E`.

## Control Flow
Probe evaluates `_GCP` to discover capabilities, masks wake support if `_PRW` is absent, allocates driver data, enables wakeup/runtime PM, registers a devm cleanup action, and optionally registers an RTC device when real-time support exists. Sysfs writes for alarms and policies translate strings such as `disabled` and `never` into the special `ACPI_TAD_WAKE_DISABLED` value before calling `_STV` or `_STP`; reads call `_TIV` or `_TIP`. Real-time access uses `_GRT` and `_SRT` with packed buffers. The RTC alarm path computes a relative number of seconds between current TAD time and target alarm time, writes the AC timer, and mirrors the value into the DC timer if supported. Removal disables timers, clears wake status, and shuts down runtime PM.

## Dependencies
The file depends on ACPI method evaluation, runtime PM helpers, platform bus enumeration, sysfs attribute groups, optional RTC class support, and system sleep support.

## Integration Points
Userspace sees device attributes for capabilities, alarms, policies, statuses, and possibly time. The RTC subsystem integrates through `rtc_class_ops`. Firmware integration is through `_GCP`, `_PRW`, `_GRT`, `_SRT`, `_STV`, `_TIV`, `_STP`, `_TIP`, `_GWS`, and `_CWS`.

## Risks
The driver assumes the ACPI PM domain is attached and handling power transitions correctly. Alarm programming is relative, so bad TAD current-time reads yield bad wake deadlines. Capability gating is critical because sysfs visibility and RTC registration depend on firmware claims. The probe code contains a likely readability bug in `if (ACPI_TAD_AC_WAKE)` where a capability test was probably intended, but the constant is nonzero and therefore always enters the wakeup setup block.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_TAD`, producing module `acpi_tad`. Runtime verification should cover capability detection, conditional sysfs visibility, successful AC/DC timer programming, status clearing, real-time get/set, RTC alarm mirroring between AC/DC timers, and correct cleanup that disables timers on remove.
