# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/init.c

## Purpose

`init.c` initializes and tears down mwifiex adapter/private runtime state after the bus layer has allocated an adapter and before/after firmware use. It sets default station/AP state, allocates command and sleep-confirm buffers, initializes locks/lists/queues/timers, sends firmware initialization commands, cleans per-interface resources, and downloads firmware through bus operation hooks.

## Important APIs/Data Structures

- Public lifecycle functions:
  - `mwifiex_init_lock_list()`
  - `mwifiex_init_priv()`
  - `mwifiex_init_fw()`
  - `mwifiex_free_priv()`
  - `mwifiex_shutdown_drv()`
  - `mwifiex_free_cmd_buffers()`
  - `mwifiex_dnld_fw()`
- Queue helpers:
  - `mwifiex_set_trans_start()`
  - `mwifiex_wake_up_net_dev_queue()`
  - `mwifiex_stop_net_dev_queue()`
- Internal helpers:
  - `mwifiex_add_bss_prio_tbl()` and `mwifiex_delete_bss_prio_tbl()` maintain BSS priority scheduling nodes.
  - `mwifiex_allocate_adapter()` allocates command buffers and the sleep-confirm skb.
  - `mwifiex_init_adapter()` fills adapter defaults and formats `struct mwifiex_opt_sleep_confirm`.
  - `mwifiex_adapter_cleanup()` cancels timers/work and wakes waiters.
  - `mwifiex_invalidate_lists()` deletes list heads before command buffer free.
  - `wakeup_timer_fn()` handles firmware wakeup timeout and triggers bus reset if available.
  - `fw_dump_work()` uploads a device dump through the main dump path.
- Key state objects: `struct mwifiex_adapter`, `struct mwifiex_private`, `struct mwifiex_bss_prio_tbl`, `struct mwifiex_bss_prio_node`, `struct cmd_ctrl_node`, and `struct sk_buff` queues.

## Control Flow

Firmware initialization through `mwifiex_init_fw()`:

1. Marks hardware as initializing.
2. Calls `mwifiex_allocate_adapter()` to allocate command buffers and sleep confirmation skb.
3. Calls `mwifiex_init_adapter()` to set adapter defaults for power save, scan timing, host sleep, capabilities, TX buffer size, interface limits, timers, and firmware dump work.
4. Iterates every `adapter->priv[]`, calling `mwifiex_init_priv()` to reset connection/security/WMM/scan/TDLS/AP fields and add BSS priority nodes.
5. If manufacturing mode is off, sends `mwifiex_sta_init_cmd()` for every interface, with `first_sta` true for the first.
6. Verifies the pending command queue is empty, marks hardware ready, and calls `if_ops.init_fw_port()` when present.

Shutdown through `mwifiex_shutdown_drv()`:

1. Returns early if already not ready.
2. Cancels/recycles the current command and command timer if needed.
3. For every private interface, cleans TDLS, CAC, TX/RX queues, BSS priority nodes, and current beacon cache.
4. Completes and drops queued TX skbs and queued RX skbs.
5. Calls `mwifiex_adapter_cleanup()` to stop wakeup/dump timers, cancel pending commands, and wake wait queues.
6. Marks hardware not ready.

Firmware download through `mwifiex_dnld_fw()`:

1. Checks whether firmware is already running.
2. If supported, arbitrates download ownership via `if_ops.check_winner_status()`.
3. Calls `if_ops.prog_fw()` when a firmware image should be programmed.
4. Polls firmware active status with `if_ops.check_fw_status()`.

## Dependencies

- Includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, and `11n.h`.
- Relies on bus callbacks in `adapter->if_ops`: `check_fw_status`, `check_winner_status`, `prog_fw`, `init_fw_port`, and `card_reset`.
- Relies on command helpers such as `mwifiex_alloc_cmd_buffer()`, `mwifiex_free_cmd_buffer()`, `mwifiex_cancel_all_pending_cmd()`, `mwifiex_recycle_cmd_node()`, and `mwifiex_sta_init_cmd()`.
- Relies on cleanup helpers outside this file: `mwifiex_clean_txrx()`, `mwifiex_free_curr_bcn()`, `mwifiex_clean_auto_tdls()`, `mwifiex_abort_cac()`, `mwifiex_write_data_complete()`, and `mwifiex_upload_device_dump()`.
- Uses kernel primitives for timers, work, skbs, atomic counters, spinlocks, wait queues, list heads, and netdev queues.

## Integration Points

- `main.c` calls `mwifiex_init_lock_list()` during adapter registration and reinit, `mwifiex_init_fw()` after firmware download, `mwifiex_shutdown_drv()` during remove/shutdown/reinit errors, and `mwifiex_free_cmd_buffers()` during teardown.
- Bus drivers call or indirectly reach `mwifiex_dnld_fw()` via `if_ops.dnld_fw` fallback.
- WMM and 11n paths depend on initialization of per-TID RA lists, reorder tables, BA stream lists, and WMM defaults.
- Power-save paths depend on `adapter->sleep_cfm` being preformatted with `HostCmd_CMD_802_11_PS_MODE_ENH` and `SLEEP_CONFIRM`.
- Firmware dump handling connects delayed work initialized here to dump upload logic in `main.c`.

## Risks

- Allocation failure paths in `mwifiex_allocate_adapter()` can leave previously allocated command buffers if sleep confirmation allocation fails; caller-level teardown must cover this.
- `mwifiex_invalidate_lists()` calls `list_del()` on list heads before command buffer free; it assumes all list heads were initialized and not already invalidated.
- Teardown must avoid double-freeing skbs and list nodes while RX/TX/workqueue paths are still active.
- `wakeup_timer_fn()` forcibly marks hardware reset and cancels commands; race-sensitive interaction with normal wakeup completion and bus reset callbacks needs care.
- `mwifiex_init_priv()` resets many security and connection fields; partial initialization failure can leave some interfaces initialized and others not.
- Firmware download is bus-specific and timing-sensitive; status polling constants and winner arbitration must align with hardware.

## Test/Build Signals

- Build signals include no missing prototypes for exported functions and no list/timer/work API warnings.
- Initialization smoke test: firmware downloads, init commands complete, command pending queue is empty, and interfaces can be created by `main.c`.
- Teardown smoke test: remove/reset leaves no pending RX/TX/CMD counters, no timer/workqueue use-after-free, and no stuck waiters.
- Power-save signal: sleep confirm commands are accepted and wakeup timer does not fire during normal wakeup.
- Firmware download signal: already-running firmware path skips download; winner arbitration path skips download for non-winner; programmed path reaches active firmware status.
