# Research: sources/linux/drivers/firmware/imx/misc.c

## Purpose
Implements client-side legacy SCU MISC and PM RPC helpers for setting/getting controls and starting/stopping CPUs.

## Important APIs/data structures
Exports `imx_sc_misc_set_control()`, `imx_sc_misc_get_control()`, and `imx_sc_pm_cpu_start()`. Message structs encode SET_CONTROL, GET_CONTROL, and CPU_START RPC payloads.

## Control flow
Each helper fills an `imx_sc_rpc_msg` header, populates request fields, calls `imx_scu_call_rpc()`, and copies response data where applicable.

## Dependencies
Depends on `linux/firmware/imx/svc/misc.h`, SCU RPC constants, and the SCU IPC core.

## Integration points
Used by i.MX platform clients that need resource controls or CPU power/start control through SCFW.

## Risks
The helpers trust caller-supplied IPC handles and resource/control IDs. Firmware returns are propagated directly through SCU error mapping.

## Test/build signals
Built as part of `CONFIG_IMX_SCU`. Test signals are successful control reads/writes and CPU start requests on SCU-based i.MX8 systems.
