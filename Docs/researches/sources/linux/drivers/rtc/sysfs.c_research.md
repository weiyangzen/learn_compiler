# Research: sources/linux/drivers/rtc/sysfs.c

## Purpose
This file defines the generic sysfs interface for RTC class devices. It exports standard read-only and read/write RTC attributes, controls attribute visibility based on device capabilities, and provides helper APIs for RTC drivers to append their own attribute groups.

## Important APIs/Data Structures
- Device attributes include `name`, `date`, `time`, `since_epoch`, `max_user_freq`, `hctosys`, `wakealarm`, `offset`, and `range`.
- `rtc_attrs`, `rtc_attr_group`, and `__ATTRIBUTE_GROUPS(rtc_attr)` define the default RTC class attribute groups.
- `rtc_get_dev_attribute_groups()` returns the default groups for RTC device registration.
- `rtc_add_groups()` and `rtc_add_group()` append driver-supplied attribute groups to an RTC device.

## Control Flow
Show callbacks read RTC state through core helpers (`rtc_read_time`, `rtc_read_alarm`, `rtc_read_offset`) and format output using `sysfs_emit()`. `max_user_freq_store()` parses an unsigned value, rejects zero or values at least 4096, and updates the device field. `wakealarm_store()` reads current time, parses absolute, relative (`+N`), or push (`+=N`) alarm input, prevents accidental overwrite of an active alarm unless push semantics are used, disables alarms for past/nonfuture writes, and calls `rtc_set_alarm()`. Visibility is decided per attribute: `wakealarm` is hidden unless the parent can wake and RTC alarm feature is present; `offset` is hidden without `set_offset`; `range` is hidden if min and max are equal. Group append allocates a new NULL-terminated group array with devm memory and replaces `rtc->dev.groups`.

## Dependencies
The file depends on RTC core APIs and `rtc-core.h`, kstrtox parsing helpers, sysfs/device attributes, devm allocation, and optional `CONFIG_RTC_HCTOSYS_DEVICE` state.

## Integration Points
Every registered RTC device can receive these groups via RTC core setup. Driver-specific attributes, such as chip trim files, can be appended through exported `rtc_add_group(s)`.

## Risks
`wakealarm_store()` has only minimal locking and explicitly cannot fully prevent races with `/dev/rtcN` users. Attribute semantics expose RTC timezone, which may be local time on PC-compatible systems rather than UTC. Push alarm behavior depends on an already enabled alarm and returns `-EINVAL` otherwise. Replacing `rtc->dev.groups` must avoid freeing the static default group pointer.

## Test/Build Signals
Build signals are RTC core compilation and exported symbol resolution for `rtc_add_group(s)`. Runtime signals include correct sysfs visibility, parsing failures for invalid writes, `-EBUSY` on active wakealarm overwrite, offset visibility only for calibrated drivers, and hctosys reporting when configured.
