# Research: sources/linux/drivers/rtc/rtc-imx-sm-bbm.c

## Purpose
This file implements an i.MX System Manager BBM RTC driver using the SCMI i.MX BBM protocol. It exposes firmware-backed RTC time and alarm operations and reports BBM RTC notifications as RTC alarm events.

## Important APIs and Data Structures
- `struct scmi_imx_bbm` stores protocol ops, RTC device, protocol handle, and notifier block.
- `smci_imx_bbm_rtc_ops` exposes read, set, set-alarm, and alarm IRQ enable methods.
- `scmi_imx_bbm_rtc_notifier()` maps SCMI BBM RTC notifications to `RTC_AF | RTC_IRQF`.
- `scmi_imx_bbm_rtc_init()` allocates the RTC, registers the notifier, and registers the device.

## Control Flow
SCMI probe verifies a handle, allocates state, gets the i.MX BBM protocol and protocol handle, marks the device wake-capable, stores driver data, and initializes the RTC. Reads call `rtc_time_get(ph, 0, &val)` and convert seconds. Sets convert `rtc_time` to seconds and call `rtc_time_set(ph, 0, val)`. Setting an alarm converts the requested time and calls `rtc_alarm_set(ph, 0, true, val)`. Alarm IRQ disable calls `rtc_alarm_set(..., false, 0)`; enable is a no-op because alarm setting enables it.

## Dependencies
The driver depends on the SCMI core, SCMI i.MX protocol headers, RTC core, notifier support, and SCMI device matching for `SCMI_PROTOCOL_IMX_BBM`.

## Integration Points
It binds as SCMI driver `scmi-imx-bbm-rtc` with device ID `"imx-bbm-rtc"`. User space sees a firmware-backed RTC with range capped at `U32_MAX`. Alarm events come through SCMI notification registration rather than a Linux IRQ line.

## Risks
Alarm enable semantics are asymmetric: enabling does nothing unless `set_alarm()` has already programmed and enabled firmware alarm state. The notifier logs unexpected non-RTC BBM events with `pr_err()`. Range is capped to 32-bit seconds even though firmware values are `u64`. Wake capability is disabled only if init fails.

## Test/Build Signals
Build with SCMI i.MX BBM protocol support. Runtime checks should cover protocol discovery, get/set time calls, alarm programming and disable behavior, notification delivery to `rtc_update_irq()`, and probe failure cleanup of wake capability.
