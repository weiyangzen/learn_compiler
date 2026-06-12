# Research: sources/linux/drivers/rtc/rtc-imx-sc.c

## Purpose
This file implements the NXP i.MX System Controller RTC driver. It delegates time and alarm operations to SCU firmware through RPC and secure monitor calls.

## Important APIs and Data Structures
- Global `rtc_ipc_handle` stores the SCU IPC handle and global `imx_sc_rtc` stores the RTC device for notifier use.
- `imx_sc_msg_timer_get_rtc_time` and `imx_sc_msg_timer_rtc_set_alarm` define packed SCU RPC payloads.
- `imx_sc_rtc_ops` exposes read, set, alarm set, and alarm IRQ enable callbacks.
- `imx_sc_rtc_alarm_sc_notifier` receives SCU RTC IRQ notifications and reports RTC alarm events.

## Control Flow
Probe obtains the SCU handle, marks wakeup-capable, allocates/registers the RTC with range `0..U32_MAX`, and registers an SCU IRQ notifier. `read_time()` sends an SCU timer RPC for seconds since 1970 and converts the returned value. `set_time()` packs year/month, day/hour, and minute/second into SMC arguments for `IMX_SIP_SRTC_SET_TIME`. `set_alarm()` sends a timer RPC with full calendar fields, then enables or disables the SCU RTC IRQ group. The notifier filters for RTC group/event and calls `rtc_update_irq()`.

## Dependencies
The driver depends on NXP SCU firmware APIs, ARM SMCCC, i.MX resource bindings, platform/OF infrastructure, RTC core, and module support.

## Integration Points
It binds to `fsl,imx8qxp-sc-rtc`. Firmware owns the actual RTC hardware, so Linux integration is through SCU RPC, SMC, and SCU IRQ notifier. User space gets RTC time and alarm support if firmware implements the functions.

## Risks
The global RTC pointer and IPC handle make this effectively single-instance. The notifier is registered but there is no explicit remove/unregister path. Firmware return codes directly determine behavior, and set-time uses a different SMC path than read/alarm RPCs. Alarm enable can be called independently and only toggles the SCU IRQ group.

## Test/Build Signals
Build with i.MX SCU firmware support and ARM SMCCC. Runtime checks should validate SCU handle acquisition, successful get/set time firmware calls, alarm RPC and IRQ group enable, notifier alarm delivery, and behavior when firmware returns errors.
