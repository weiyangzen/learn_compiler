# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-scu.c

## Purpose
This file implements the i.MX SCU-backed pinctrl helpers used by i.MX platforms where pad mux/config writes are mediated by System Controller Unit firmware rather than direct MMIO. It provides IPC initialization, get/set pin configuration RPCs, and SCU-specific device tree pin tuple parsing for the shared i.MX pinctrl core.

## Important APIs/Data Structures
Exported APIs are `imx_pinctrl_sc_ipc_init()`, `imx_pinconf_get_scu()`, `imx_pinconf_set_scu()`, and `imx_pinctrl_parse_pin_scu()`. RPC payload structures include `imx_sc_msg_req_pad_set`, `imx_sc_msg_req_pad_get`, `imx_sc_msg_resp_pad_get`, and `imx_sc_msg_gpio_set_pad_wakeup`. The file uses `struct imx_sc_ipc *pinctrl_ipc_handle` as the shared firmware IPC handle.

## Control Flow
`imx_pinctrl_sc_ipc_init()` enables the SCU wake interrupt group for pad wakeups and obtains the SCU IPC handle. `imx_pinconf_get_scu()` sends an `IMX_SC_PAD_FUNC_GET` RPC and returns the firmware pad value. `imx_pinconf_set_scu()` has two paths: one config value is treated as a wakeup setting and sent with `IMX_SC_PAD_FUNC_SET_WAKEUP`; two values are interpreted as mux plus config, combined with pad-control enable bits, and sent with `IMX_SC_PAD_FUNC_SET`. `imx_pinctrl_parse_pin_scu()` consumes three big-endian cells: pin ID, mux mode, and config.

## Dependencies
The file depends on the i.MX SCU firmware API, the common i.MX pinctrl structures in `pinctrl-imx.h`, pinctrl core types, OF address support, and module infrastructure.

## Integration Points
The helpers are exported GPL symbols for SCU-based i.MX pinctrl SoC drivers. They integrate with the shared i.MX parser through `struct imx_pin` and SCU-specific `pin->conf.scu` fields. Firmware owns the final hardware writes and wakeup programming.

## Risks
The global IPC handle must be initialized before get/set helpers are used. `imx_pinconf_set_scu()` treats `num_configs == 1` as wakeup programming and any other expected case as exactly two values, so malformed callers can trigger the warning path or send unintended data. Firmware RPC errors propagate directly and hardware visibility depends on SCU behavior.

## Test/Build Signals
Build requires `linux/firmware/imx/sci.h` and the shared i.MX pinctrl definitions. Runtime signals include successful `imx_scu_get_handle()`, no RPC errors from `imx_scu_call_rpc()`, expected debug logs for pad writes/wakeup, and working pin states on SCU-managed i.MX boards.
