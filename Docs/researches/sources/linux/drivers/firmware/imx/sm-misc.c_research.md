# Research: sources/linux/drivers/firmware/imx/sm-misc.c

## Purpose
Wraps i.MX SCMI MISC protocol controls, event registration, and firmware syslog exposure through debugfs.

## Important APIs/data structures
Exports `scmi_imx_misc_ctrl_set()` and `scmi_imx_misc_ctrl_get()`. Global `imx_misc_ctrl_ops`, protocol handle `ph`, and notifier block `scmi_imx_misc_ctrl_nb` manage SCMI MISC access.

## Control flow
Probe obtains protocol ops, parses DT `nxp,ctrl-ids` as source/flag pairs, registers a dummy event notifier for each source, requests firmware notification, creates `debugfs/scmi_imx/syslog`, and registers cleanup. `syslog_show()` fetches up to 4 KiB of firmware syslog words and dumps hex.

## Dependencies
Uses SCMI protocol APIs, OF property parsing, debugfs, seq_file, cleanup helpers, and i.MX SCMI protocol definitions.

## Integration points
SCMI driver `scmi-imx-misc-ctrl` exposes board-control APIs to clients and firmware syslog through debugfs.

## Risks
Odd `nxp,ctrl-ids` counts are rejected. The notifier is currently a dummy to satisfy SCMI registration, so event content is not consumed. Debugfs creation errors are not strongly checked before cleanup registration.

## Test/build signals
Built by `CONFIG_IMX_SCMI_MISC_DRV` if the Makefile rule expands correctly. Runtime tests cover DT parsing, SCMI notify requests, exported control get/set, and debugfs syslog reads.
