# Research: sources/linux/drivers/platform/x86/intel/rst.c

## Purpose
Implements a small Intel Rapid Start Technology ACPI platform driver that exposes wakeup event and wakeup timeout controls through sysfs.

## Important APIs/Data Structures
Defines two `struct device_attribute` objects: `wakeup_events` and `wakeup_time`, both mode `0600`. Show/store handlers call ACPI methods `GFFS`/`SFFS` and `GFTV`/`SFTV` respectively.

## Control Flow
Probe gets the ACPI companion and creates `wakeup_time`, then `wakeup_events`; if the second creation fails it removes the first. Reads evaluate the getter method and print the integer value. Writes parse an unsigned long from the sysfs buffer and execute the setter method. Remove deletes both files.

## Dependencies
Uses ACPI method evaluation/execution, platform driver matching, sysfs device files, and kernel string-to-integer parsing.

## Integration Points
Matches ACPI id `INT3392` as platform driver `intel_rapid_start`. User space configures firmware Rapid Start wake behavior through the ACPI companion device sysfs attributes.

## Risks
Firmware method absence or failure is reported only as `-EINVAL`. Values are passed directly to firmware after numeric parsing, with no local range validation. The sysfs files are attached to the ACPI companion device rather than the platform device.

## Test/Build Signals
Build is straightforward module/platform-driver coverage. Runtime signals are the existence of `wakeup_events` and `wakeup_time`, successful ACPI method calls, and `-EINVAL` on unsupported firmware methods.
