# Research: sources/linux/drivers/iio/common/Kconfig

## Purpose
This Kconfig file is the aggregation point for IIO common helper subsystems. It sources common support menus for ChromeOS EC, HID sensors, InvenSense timestamping, Measurement Specialties sensors, SCMI sensors, Samsung SSP sensors, and ST sensors.

## Important APIs/Data Structures
There are no C APIs or data structures. The important interface is the `source` list, which determines which subordinate Kconfig files participate in the kernel configuration tree.

## Control Flow
Kconfig processing enters this file from the wider IIO tree and then includes each common subsystem's Kconfig in order. Options are defined entirely by the sourced files.

## Dependencies
It depends on the relative Kconfig files under `drivers/iio/common/*`. It also references `st_sensors/Kconfig`, which is outside this work item but part of the same directory fan-out.

## Integration Points
Any IIO driver selecting a common helper option relies on this file to make that option visible. The corresponding Makefile builds subdirectories independently through `obj-y`.

## Risks
Adding, removing, or reordering sources can hide config symbols or disturb menu organization. Because this is build-system glue, mistakes manifest as missing configuration options rather than runtime failures.

## Test/Build Signals
Run Kconfig menu generation or a kernel configuration pass and confirm all common IIO menus/options appear. Build tests should verify no sourced path is missing.
