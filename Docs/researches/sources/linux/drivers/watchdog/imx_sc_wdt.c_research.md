# Research: sources/linux/drivers/watchdog/imx_sc_wdt.c

## Purpose
NXP i.MX system-controller watchdog driver. It controls a firmware-owned watchdog through ARM SMC calls and SCU IRQ notifications instead of direct MMIO.

## Important APIs/data structures
- `struct imx_sc_wdt_device` contains the watchdog device and SCU IPC handle.
- SMC function IDs under `IMX_SIP_TIMER` perform start, stop, ping, timeout, pretimeout, action, and status operations.
- `imx_sc_wdt_ops` supports start, stop, ping, set_timeout, and set_pretimeout.
- `imx_sc_wdt_info` advertises keepalive, set-timeout, magic close, and pretimeout.

## Control flow
Probe obtains an SCU IPC handle, allocates state, initializes watchdog limits, sets nowayout and restart priority behavior, registers SCU IRQ notification, configures default action, checks firmware running status, and registers the watchdog. Start sends timeout then start SMC calls. Stop sends the stop call unless nowayout prevents it. Ping and timeout programming are direct SMC calls. Pretimeout validates range and sends the firmware pretimeout value. SCU IRQ notification invokes `watchdog_notify_pretimeout()`.

## Dependencies
Depends on ARM SMCCC calls, NXP i.MX SCU IPC/IRQ APIs, OF compatible matching, platform driver infrastructure, and watchdog core.

## Integration points
Matches `fsl,imx8qxp-sc-wdt`. Integrates with firmware timer service, SCU watchdog interrupt group, and watchdog core device registration. Cleanup unregisters SCU IRQ notifications through a devm action.

## Risks
All operational semantics are delegated to firmware, so return-code mapping and firmware availability are critical. Busy firmware status (`SC_TIMER_ERR_BUSY`) affects running-state detection. Pretimeout delivery depends on SCU IRQ plumbing. Stop behavior must honor nowayout while still coordinating with firmware.

## Test/build signals
Build requires i.MX SCU and SMCCC support. Runtime signals include successful IPC acquisition, SMC command success, pretimeout notification delivery, and correct boot/running detection from firmware status.
