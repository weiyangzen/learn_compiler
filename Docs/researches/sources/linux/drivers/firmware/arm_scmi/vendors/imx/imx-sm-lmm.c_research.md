# Research: sources/linux/drivers/firmware/arm_scmi/vendors/imx/imx-sm-lmm.c

## Purpose
`imx-sm-lmm.c` implements the NXP i.MX SCMI Logical Machine Management vendor protocol, exposing logical machine info, boot/power-on, reset-vector set, and shutdown operations.

## Important APIs/Data Structures
`enum scmi_imx_lmm_protocol_cmd` defines attributes, boot, reset, shutdown, wake, suspend, notify, reset reason, power on, and reset-vector commands.

`struct scmi_imx_lmm_priv` stores discovered logical machine count.

`struct scmi_msg_imx_lmm_attributes_out` carries logical machine ID, attributes, state, error status, and name.

`struct scmi_imx_lmm_reset_vector_set_in` and `struct scmi_imx_lmm_shutdown_in` define command payloads.

`scmi_imx_lmm_proto_ops` exposes power/boot, info, reset-vector set, and shutdown operations.

## Control Flow
Initialization reads protocol attributes, extracts logical machine count, rejects counts above `SCMI_IMX_LMM_NR_MAX`, and stores private state.

Operations validate logical machine IDs for boot/power-on and shutdown. Info query sends `SCMI_IMX_LMM_ATTRIBUTES` and fills the public info structure. Shutdown preserves only the graceful flag. Reset-vector set sends LM ID, CPU ID, zeroed flags, and vector halves.

## Dependencies
The file depends on public SCMI APIs, `linux/scmi_imx_protocol.h`, SCMI `protocols.h`, module support, and kernel bit/endian helpers.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_IMX_LMM` with NXP i.MX vendor/sub-vendor IDs. It is intended for i.MX logical-machine consumers gated by `IMX_SCMI_LMM_DRV`.

## Risks
`scmi_imx_lmm_reset_vector_set()` does not validate `lmid`, unlike boot/shutdown, so invalid IDs depend on firmware rejection. Several command IDs are declared but not exposed by ops. `strscpy(info->name, out->name)` relies on destination size inference.

## Test/Build Signals
Build with `CONFIG_IMX_SCMI_LMM_EXT`. Runtime signals include version and logical-machine-count logs, rejection of over-limit counts, successful info queries, boot/power-on operations, reset-vector programming, and graceful/non-graceful shutdown transfers.
