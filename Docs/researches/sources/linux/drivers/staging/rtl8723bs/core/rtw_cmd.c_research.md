# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_cmd.c

## Purpose

`rtw_cmd.c` implements the RTL8723BS driver's serialized command execution path. It owns command and event private-data initialization, command queueing/dequeueing, the command kernel thread, host-to-controller command object construction, C2H deferred handling, and post-command callbacks that translate firmware/MLME outcomes back into driver state.

## Important APIs and Data Structures

- `struct cmd_priv` holds the command queue, aligned command/response buffers, command counters, stop flag, completion objects, thread-running atomic, and submit-context mutex.
- `struct evt_priv` owns the C2H work item and circular buffer used to defer firmware events out of interrupt-sensitive paths.
- `struct cmd_obj` carries a command code, parameter buffer, optional response buffer, result code, submit context, and adapter pointer.
- `rtw_cmd_callback[]` maps command codes to completion callbacks such as `rtw_joinbss_cmd_callback`, `rtw_disassoc_cmd_callback`, and `rtw_createbss_cmd_callback`.
- `wlancmds[]` maps command codes to command handlers, mostly MLME-extension handlers such as `join_cmd_hdl`, `disconnect_hdl`, `sitesurvey_cmd_hdl`, `setkey_hdl`, and `rtw_drvextra_cmd_hdl`.
- Public command constructors include `rtw_sitesurvey_cmd`, `rtw_createbss_cmd`, `rtw_startbss_cmd`, `rtw_joinbss_cmd`, `rtw_disassoc_cmd`, `rtw_setopmode_cmd`, `rtw_setstakey_cmd`, `rtw_clearstakey_cmd`, `rtw_addbareq_cmd`, `rtw_lps_ctrl_wk_cmd`, `rtw_ps_cmd`, and C2H helpers.

## Control Flow

Initialization starts with `rtw_init_cmd_priv`, which creates completions, initializes `cmd_queue`, allocates aligned command and response buffers, and initializes `sctx_mutex`. `rtw_init_evt_priv` initializes event counters, the C2H work item, and the C2H circular queue. Shutdown paths cancel work, drain event buffers, free queued C2H allocations, and free command buffers.

Command submitters allocate a `cmd_obj` and a command-specific parameter structure, initialize fields with `init_h2fwcmd_w_parm_no_rsp` or manual setup, then call `rtw_enqueue_cmd`. The enqueue path sets the adapter pointer, filters out most commands before hardware initialization or after command-thread shutdown, appends the object to `cmd_queue` under spinlock, and completes `cmd_queue_comp`.

`rtw_cmd_thread` waits on `cmd_queue_comp`, aborts on driver stop, surprise removal, or stop request, registers command-thread liveness, dequeues commands, copies parameters into the shared aligned command buffer, dispatches through `wlancmds[]`, records the H2C result, signals any submit context, and runs the matching callback from `rtw_cmd_callback[]`. On exit it drains and frees queued commands, including nested `drvextra_cmd_parm->pbuf` for driver-extra commands.

Join and scan commands set MLME state before enqueueing. `rtw_sitesurvey_cmd` frees stale scan entries, builds an SSID/channel scan list, sets `_FW_UNDER_SURVEY`, and arms `scan_to_timer` on successful enqueue. `rtw_joinbss_cmd` builds a secured association request from the chosen `wlan_network`, restructures WPA/WPA2/WMM/HT IEs, records AP vendor, and enqueues `_JoinBss_CMD_`. Disconnect, opmode, key, BA, and AP start commands either enqueue or execute directly depending on caller flags.

Driver-extra commands multiplex periodic and deferred work through `_Set_Drv_Extra`. `rtw_drvextra_cmd_hdl` dispatches `DYNAMIC_CHK_WK_CID`, power-save controls, DTIM changes, high-queue checks, security reset, association cleanup, C2H handling, rate-mask refresh, and BT info forwarding.

C2H events enter through `c2h_wk_callback`. The work item pops queued events, reads and clears hardware C2H data when needed, validates events through HAL hooks, handles CCX events directly, and enqueues other events back into the command thread with `rtw_c2h_wk_cmd`.

## Dependencies

- Includes `drv_types.h`, `hal_btcoex.h`, `linux/jiffies.h`, `linux/align.h`, and `linux/delay.h`.
- Depends heavily on MLME state helpers (`check_fwstate`, `set_fwstate`, `_clr_fwstate_`), scan/join/security IE helpers from `rtw_mlme.c`, station/key helpers, and MLME-extension command handlers.
- Uses HAL and coexistence hooks such as `rtw_hal_dm_watchdog`, `rtw_hal_set_hwreg`, `rtw_hal_set_hwreg_with_buf`, `rtw_hal_c2h_valid`, `rtw_hal_c2h_handler`, `hal_btcoex_Handler`, and `hal_btcoex_BtInfoNotify`.
- Uses Linux kernel synchronization and timing primitives: completions, spinlocks, mutexes, work items, timers, `jiffies`, `fsleep`, and `msleep`-style delays.

## Integration Points

- `rtw_ioctl_set.c` calls command constructors for scans, joins, disconnects, mode changes, authentication, and keys.
- `rtw_mlme.c` consumes command callbacks and also schedules driver-extra commands for dynamic checks, security reset, scan/association timeouts, roaming, LPS, and BA setup.
- MLME-extension command handlers perform the firmware-facing operations selected by `wlancmds[]`.
- The power-control subsystem integrates through LPS/IPS helpers and firmware H2C power-mode updates.
- The Bluetooth coexistence layer receives scan, media status, special packet, dynamic watchdog, and BT info notifications from command-thread context.
- C2H processing bridges interrupt/workqueue context and the serialized command thread.

## Risks

- Memory ownership is command-code-specific. `_JoinBss_CMD_` and `_CreateBss_CMD_` deliberately do not free `parmbuf` in `rtw_free_cmd_obj`, while driver-extra commands may own nested `pbuf`; adding commands without matching ownership rules can leak or double-free.
- Several command paths allocate with `GFP_ATOMIC`, so failure behavior is common and must leave MLME state consistent. Scan setup rolls back `_FW_UNDER_SURVEY`, but other state transitions depend on later timers/callbacks.
- `rtw_startbss_cmd` supports synchronous waiting through `submit_ctx`; misuse of the `sctx_mutex` or command-object lifetime can race with timeout handling.
- The command thread copies parameters into one shared `cmd_buf`; command handlers must not retain that buffer after return unless they own a separate copy.
- C2H handling intentionally avoids direct I/O in the SDIO interrupt-sensitive helper. Moving register access back into that path risks deadlocks.
- Dynamic watchdog, LPS, BT coexistence, and scan/join commands all share this serialization lane. Long waits such as high-queue polling can delay unrelated MLME progress.

## Test and Build Signals

- Compile coverage should catch command-table/handler prototype mismatches, missing command IDs, and structure-size changes.
- Runtime smoke signals are successful command-thread startup/shutdown, no leaked queued commands on module unload, scan completion callbacks, join success/failure callbacks, and C2H event handling without deadlock.
- Useful behavioral tests include scan while linked, join timeout, disconnect during join, AP/IBSS create, WEP/WPA key programming, LPS enter/leave under traffic, and BT coexistence event forwarding.
- Debug counters `cmd_issued_cnt`, `cmd_done_cnt`, `rsp_cnt`, C2H queue depth, and MLME timers provide practical instrumentation for regressions.
