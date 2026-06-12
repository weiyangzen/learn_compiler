# Research: sources/linux/include/linux/scmi_imx_protocol.h

## Purpose
Declares NXP i.MX vendor SCMI protocol IDs, notification reports, and protocol operation tables for BBM, MISC, LMM, and CPU control extensions.

## Important APIs/Data Structures
Defines protocol IDs `SCMI_PROTOCOL_IMX_LMM`, `SCMI_PROTOCOL_IMX_BBM`, `SCMI_PROTOCOL_IMX_CPU`, `SCMI_PROTOCOL_IMX_MISC`, vendor strings, `struct scmi_imx_bbm_proto_ops`, `enum scmi_nxp_notification_events`, `struct scmi_imx_bbm_notif_report`, `struct scmi_imx_misc_ctrl_notify_report`, `struct scmi_imx_misc_proto_ops`, LMM constants, `enum scmi_imx_lmm_state`, `struct scmi_imx_lmm_info`, `struct scmi_imx_lmm_proto_ops`, and `struct scmi_imx_cpu_proto_ops`.

## Control Flow
SCMI clients obtain protocol handles and call operation-table methods to set/get RTC time, alarms, button state, misc controls, syslog, LMM power/info/reset/shutdown, and CPU reset/start state. Notifications report BBM RTC/button events or misc control changes with timestamps and IDs.

## Dependencies
Includes bitfield, device, notifier, SCMI protocol, and types headers; depends on SCMI core handle definitions and NXP i.MX protocol implementations.

## Integration Points
Used by i.MX platform drivers and SCMI client drivers to access vendor-specific firmware services for lifecycle management, battery-backed module RTC/button events, miscellaneous controls, and CPU boot control.

## Risks
Protocol IDs are vendor extension values and must match firmware. Operation tables are function-pointer contracts; clients must handle absent protocols and error returns. Notification event numeric overlap is per protocol and should not be mixed across protocols.

## Test/Build Signals
Build with SCMI/i.MX users. Runtime signals include firmware protocol discovery, RTC/alarm operations, misc notification delivery, LMM state queries, CPU start/reset-vector control, and error-path handling for unsupported IDs.
