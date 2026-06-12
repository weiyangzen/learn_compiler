# Research: sources/linux/drivers/firmware/arm_scmi/vendors/imx/imx-sm-bbm.c

## Purpose
`imx-sm-bbm.c` implements the NXP i.MX SCMI BBM vendor protocol, providing RTC time/alarm operations, button state reads, and RTC/button notifications.

## Important APIs/Data Structures
`enum scmi_imx_bbm_protocol_cmd` defines GPR, RTC attributes/time/alarm, button, and notification commands.

`struct scmi_imx_bbm_info` stores discovered RTC and GPR counts.

`struct scmi_imx_bbm_set_time`, `get_time`, and `alarm_time` define RTC command payloads.

`scmi_imx_bbm_proto_ops` exposes `rtc_time_get`, `rtc_time_set`, `rtc_alarm_set`, and `button_get`.

`scmi_imx_bbm_protocol_events` exposes RTC and button notification events.

## Control Flow
Initialization reads protocol attributes and stores RTC/GPR counts. RTC operations validate `rtc_id`, build little-endian payloads, and perform SCMI transfers. Button get reads a 32-bit state.

Notification enablement maps BBM event IDs to RTC or button notify commands. RTC enable sets alarm, rollover, and updated notification bits; button enable writes a boolean flag. Incoming notification payloads are decoded into `scmi_imx_bbm_notif_report`.

## Dependencies
The file depends on public SCMI and `linux/scmi_imx_protocol.h`, SCMI `protocols.h`, SCMI notification support, module support, and kernel endian/bit helpers.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_IMX_BBM` with `SCMI_IMX_VENDOR` and `SCMI_IMX_SUBVENDOR`. i.MX RTC or button consumer drivers can acquire the vendor ops through the SCMI API.

## Risks
`scmi_imx_bbm_notify()` ignores the passed `src_id` and always uses RTC ID 0 for RTC notifications. Event source ID for RTC reports is set to the event bits rather than the RTC ID, which consumers must understand or may misroute. GPR command IDs are declared but not exposed by ops in this file.

## Test/Build Signals
Build with `CONFIG_IMX_SCMI_BBM_EXT`. Runtime signals include protocol version info, successful attribute discovery, RTC get/set/alarm transfers, button reads, and delivery of RTC/button reports through SCMI notifications.
