# Research: sources/linux/drivers/hwmon/yogafan.c

## Purpose

This platform hwmon driver reports fan speeds for selected Lenovo Yoga, Legion, and IdeaPad systems by reading ACPI EC methods selected through DMI quirks. It smooths low-resolution EC tachometer readings with a passive first-order lag plus slew-rate limiter.

## Important APIs/data structures

`struct yogafan_config` describes a DMI-selected platform profile: RPM multiplier, expected fan count, and ACPI method paths. `struct yoga_fan_data` stores resolved ACPI handles, per-fan filtered RPM values, per-fan last sample time, multiplier, and detected fan count.

The important functions are `apply_rllag_filter()`, `yoga_fan_read()`, `yoga_fan_is_visible()`, `yoga_fan_probe()`, `yoga_fan_init()`, and `yoga_fan_exit()`. The hwmon interface uses `devm_hwmon_device_register_with_info()` with one fan channel table that can expose up to eight `fan*_input` channels, filtered by visibility.

## Control flow

Module init first checks DMI against `yogafan_quirks`, registers a platform driver, then creates a simple platform device. Probe repeats the DMI lookup, copies the selected multiplier, resolves configured ACPI handles, counts the handles that exist, and registers hwmon only if at least one fan method is available.

On a fan read, `yoga_fan_read()` evaluates the ACPI method for the requested channel, multiplies the raw value, feeds it through `apply_rllag_filter()`, and returns the filtered RPM. The filter snaps near-zero raw values to zero, resets on first sample or very large sampling interval, ignores reads faster than `MIN_SAMPLING`, applies a fixed-point first-order alpha based on elapsed time, and clamps the change by `MAX_SLEW_RPM_S`.

## Dependencies

The driver depends on ACPI method evaluation, DMI matching, platform devices, hwmon info-based registration, boottime ktime, 64-bit division helpers, and Lenovo firmware conventions for EC method paths.

## Integration points

Integration is deliberately platform-specific. DMI family matches choose one of three configurations: Yoga single 8-bit fan using `FANS`, IdeaPad single 8-bit fan using `FAN0`, and Legion dual 16-bit fans using `FANS` and `FA2S`. Userspace sees a hwmon device named `yogafan` with read-only fan input channels.

## Risks

DMI family matches are broad and may include systems whose ACPI EC paths or scaling differ; probe mitigates this by requiring handle resolution. The filter is request-driven, so behavior depends on userspace polling cadence. If reads occur faster than `MIN_SAMPLING`, the returned value can remain unchanged. ACPI evaluation failures return `-EIO`. The channel table lists eight possible channels even though current configs use one or two, so visibility must remain correct.

## Test/build signals

Build requires ACPI, DMI, platform, and hwmon support. Runtime checks should confirm module refuses unsupported DMI systems, creates the platform device only on matched systems, resolves at least one ACPI handle, exposes only detected fan channels, returns sane RPM units after multiplier scaling, and smooths step changes without background work.
