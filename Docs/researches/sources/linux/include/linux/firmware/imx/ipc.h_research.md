# Research: sources/linux/include/linux/firmware/imx/ipc.h

## Purpose
This header defines the low-level i.MX System Controller Unit IPC RPC message interface.

## Important APIs/Data Structures
`struct imx_sc_rpc_msg` stores version, service, function, size, and payload. Enums identify SCU services such as PM, RM, timer, pad, misc, IRQ, abort, and wake. APIs include `imx_scu_call_rpc()` and `imx_scu_get_handle()`.

## Control Flow
Client service wrappers construct an `imx_sc_rpc_msg`, send it through `imx_scu_call_rpc()`, and receive status or response payload from SCU firmware.

## Dependencies
It includes device and type headers.

## Integration Points
i.MX SCU service headers for power, resource management, misc control, IRQs, and SoC initialization build on this common RPC transport.

## Risks
`IMX_SC_RPC_MAX_MSG` bounds message size. Incorrect service/function/size fields can cause firmware rejection or payload truncation.

## Test/Build Signals
Build signals include i.MX SCU client drivers. Runtime signals include successful `imx_scu_get_handle()` and representative SCU RPC calls for power/resource/misc services.
