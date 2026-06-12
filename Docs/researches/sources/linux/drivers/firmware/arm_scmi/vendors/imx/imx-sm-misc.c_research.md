# Research: sources/linux/drivers/firmware/arm_scmi/vendors/imx/imx-sm-misc.c

## Purpose
`imx-sm-misc.c` implements the NXP i.MX SCMI MISC vendor protocol, covering device/board controls, control notifications, build/board/config discovery logs, and system-log retrieval.

## Important APIs/Data Structures
`enum scmi_imx_misc_protocol_cmd` defines control set/get, build info, control notify, config info, syslog get, and board info commands.

`struct scmi_imx_misc_info` stores device-control count, board-control count, and reason count.

Control payloads use variable-length arrays: `struct scmi_imx_misc_ctrl_set_in` and `struct scmi_imx_misc_ctrl_get_out`.

`struct scmi_imx_misc_syslog_ipriv` carries caller output array and size pointer for iterator callbacks.

`scmi_imx_misc_proto_ops` exposes control set/get, notification request, and syslog retrieval.

`scmi_imx_misc_protocol_events` exposes `SCMI_EVENT_IMX_MISC_CONTROL` with a broad source range.

## Control Flow
Initialization reads protocol attributes, then attempts build, board, and config information discovery, ignoring `-EOPNOTSUPP` for optional commands and failing on other errors.

Control get/set validate control IDs, use max message size to bound variable-length values, and perform SCMI transfers. Notification disable sends flags zero; enable is treated as a no-op because `misc_ctrl_req_notify` is the explicit enablement API.

Syslog retrieval uses the SCMI iterator helper with caller-provided maximum size and output array, updating the size from returned/remaining firmware counts.

Incoming control notifications are converted to reports with timestamp, control ID, and flags.

## Dependencies
The file depends on public SCMI APIs, `linux/scmi_imx_protocol.h`, SCMI `protocols.h` and `notify.h`, module support, iterator helpers, and max-message-size helper support.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_IMX_MISC` with NXP i.MX vendor/sub-vendor IDs. It is intended for i.MX miscellaneous control consumers gated by `IMX_SCMI_MISC_DRV`.

## Risks
`scmi_imx_misc_ctrl_validate_id()` uses `ctrl_id > mi->nr_dev_ctrl`, which appears to allow `ctrl_id == nr_dev_ctrl` for device controls; this boundary may be off by one depending on firmware numbering. Control get requires caller-provided `val` capacity but only validates against firmware response size and max message size, not an explicit caller capacity. Notification enable semantics are unusual because the generic SCMI event enable path does nothing on enable.

## Test/Build Signals
Build with `CONFIG_IMX_SCMI_MISC_EXT`. Runtime signals include version, control-count, build, board, and config logs; successful bounded control get/set; notification report delivery; and syslog iterator behavior for supported and unsupported firmware.
