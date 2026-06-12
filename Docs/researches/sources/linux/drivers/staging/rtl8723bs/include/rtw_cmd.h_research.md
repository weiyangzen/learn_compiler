# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_cmd.h

## Purpose
Defines the driver command/event infrastructure, command objects, command and event private state, H2C command parameter structures, command IDs, callbacks, and work-item IDs.

## Important APIs/Data Structures
Important structures include `struct cmd_obj`, `struct cmd_priv`, `struct evt_priv`, C2H headers, H2C parameter structs for join/disconnect/create BSS, opmode, scan, auth, key, station key/association, rate/PHY settings, driver-extra commands, BA requests, channel changes, TDLS, and run-in-thread commands. APIs include command queueing/dequeue/free, command thread control, command/event private cleanup, event notification, many high-level command submitters (`rtw_sitesurvey_cmd`, `rtw_joinbss_cmd`, `rtw_disassoc_cmd`, `rtw_lps_ctrl_wk_cmd`, `rtw_c2h_wk_cmd`, etc.), driver-extra handling, and command callbacks. The final enum defines command IDs with `GEN_CMD_CODE`.

## Control Flow
Callers allocate or initialize a `cmd_obj`, set parameter buffer and command code, enqueue it to `cmd_priv.cmd_queue`, and wake the command thread. The command thread dispatches to handlers, may wait for firmware response, and then invokes callbacks. C2H events are buffered in `evt_priv.c2h_queue` and processed by work commands.

## Dependencies
Includes `<linux/completion.h>` and uses `struct __queue`, `struct submit_ctx`, `struct adapter`, `struct wlan_bssid_ex`, `struct wlan_network`, `struct sta_info`, rates and regulatory types.

## Integration Points
Central asynchronous control plane for MLME, security, power save, channel changes, BA setup, C2H processing, and firmware H2C traffic. It bridges `rtw_mlme.h`, `rtw_mlme_ext.h`, `rtw_pwrctrl.h`, `rtw_security.h`, and `rtl8723b_cmd.h`.

## Risks
Many command payloads use raw buffers and implicit sizes. Synchronous submit contexts can deadlock if callbacks never arrive. Command IDs are driver/firmware ABI. The command queue must shut down cleanly during unload.

## Test/Build Signals
Runtime signals include scans, joins, disconnects, key installation, power-save work commands, C2H handling, and clean command-thread termination. Build coverage must match handler tables to command IDs and payload sizes.
