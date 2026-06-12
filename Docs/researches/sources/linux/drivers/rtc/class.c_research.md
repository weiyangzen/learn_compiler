# Research: sources/linux/drivers/rtc/class.c

## Purpose
This file implements the RTC class core. It allocates and registers `struct rtc_device` instances, manages class lifecycle, handles optional hardware-clock-to-system-time setup, provides suspend/resume time correction, assigns stable IDs, initializes timer infrastructure, and wires char/proc/sysfs support through helper calls.

## Important APIs and data structures
Important APIs include `devm_rtc_allocate_device()`, `__devm_rtc_register_device()`, and deprecated `devm_rtc_device_register()`. The file defines `rtc_class`, `rtc_hctosys_ret` when configured, and internal helpers such as `rtc_allocate_device()`, `rtc_device_get_id()`, `rtc_device_get_offset()`, and devm cleanup actions. It operates on `struct rtc_device`, timerqueue nodes, RTC feature bits, and `struct rtc_wkalrm`.

## Control flow
Subsystem init registers the `rtc` class and initializes the dev interface. Allocation obtains an ID, initializes a device, default timing fields, locks, wait queues, timerqueue, alarm/update/periodic timers, and feature bits. Registration validates ops, adjusts feature flags, computes start-year offset, reads any existing alarm, prepares and adds the cdev, adds proc support, logs registration, optionally sets system time from the configured RTC, and installs a devm unregister action. Cleanup removes proc and char devices, nulls ops under lock, drains timers, cancels work, frees ID, destroys locks, and frees memory.

## Dependencies
The file depends on the RTC core header, Linux device class APIs, IDA, timers, workqueues, OF alias IDs, property reading, timekeeping APIs, and optional PM sleep support.

## Integration points
RTC hardware drivers allocate and register devices through these APIs. Optional interface files provide `rtc_dev_prepare()`, `rtc_proc_add_device()`, `rtc_get_dev_attribute_groups()`, and timer helpers. Timekeeping integration occurs through hctosys at registration and sleep-time injection during resume for the configured RTC.

## Risks
Registration continues even if cdev creation fails, setting `RTC_NO_CDEV`; userspace char access may be absent while the RTC still exists. Hctosys assumes UTC and whole-second RTC storage with a half-second adjustment. Suspend/resume compensation is sensitive to RTC read failures and large time corrections. Offset calculation depends on valid driver-provided hardware ranges and optional `start-year`.

## Test and build signals
Build requires `CONFIG_RTC_CLASS`; optional paths depend on `RTC_HCTOSYS_DEVICE`, PM sleep, proc, sysfs, and dev interface configs. Runtime signals include `/sys/class/rtc/rtcN`, registration logs, hctosys logs for the configured device, correct alias-based numbering, alarm initialization, and clean devm teardown on driver unbind.
