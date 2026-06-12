# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/cmdevt.c

## Purpose

`cmdevt.c` implements the mwifiex command and event engine. It owns command-buffer allocation, free/pending queues, command preparation dispatch, firmware download, command response processing, event dispatch, command timeout handling, host-sleep and power-save transitions, and selected command-specific prepare/response handlers such as enhanced power mode and hardware spec parsing.

## Important APIs/Data Structures

- `struct cmd_ctrl_node` instances are allocated as a fixed pool in `mwifiex_alloc_cmd_buffer()` and cycled through free, pending, current, and scan queues.
- `mwifiex_send_cmd()` is the central API for driver code to issue firmware host commands, either synchronously with a wait queue or asynchronously through the main workqueue.
- `mwifiex_exec_next_cmd()` dequeues pending commands and calls `mwifiex_dnld_cmd_to_fw()`.
- `mwifiex_process_cmdresp()` validates and dispatches firmware command responses, copies hostcmd responses, updates debug history, calls command-specific response handlers, and recycles the current command node.
- `mwifiex_process_event()` maps firmware events to a BSS private context and dispatches to STA or uAP event processors.
- Power-save APIs include `mwifiex_check_ps_cond()`, `mwifiex_hs_activated_event()`, `mwifiex_ret_802_11_hs_cfg()`, `mwifiex_process_hs_config()`, `mwifiex_process_sleep_confirm_resp()`, `mwifiex_cmd_enh_power_mode()`, and `mwifiex_ret_enh_power_mode()`.
- Hardware initialization APIs include `mwifiex_cmd_get_hw_spec()` and `mwifiex_ret_get_hw_spec()`.

## Control Flow

Command submission begins in `mwifiex_send_cmd()`. It rejects invalid adapter states such as suspend, surprise removal, host-sleep enabling, command timeout, reset state for non-init commands, and manufacturing mode. It gets a free command node, initializes it, allocates command skb payload, then dispatches command preparation to uAP or STA prepare functions. Scan commands are placed on the scan queue; other commands enter the pending queue and wake the main workqueue. Synchronous commands wait for completion.

Execution proceeds in `mwifiex_exec_next_cmd()`, which refuses to send if a command is already current or if firmware is asleep, removes the first pending command, downloads it through interface-specific `host_to_card`, records sequence/BSS info, adjusts skb length, stores debug history, arms the command timer, and updates host-sleep state.

Response handling in `mwifiex_process_cmdresp()` validates `curr_cmd` and response command ID, cancels the command timer, copies raw hostcmd responses when needed, resolves the BSS private from sequence bits, strips the return bit, logs response history, dispatches to host-sleep or STA response processing, sets wait status, recycles the node, and clears `adapter->curr_cmd`.

Event handling reads `adapter->event_cause`, applies radar-event BSS tagging when needed, records debug history, resolves a private context, stores rx metadata on the event skb, dispatches by BSS role, clears event state, and calls the interface event completion callback.

Timeout handling sets `MWIFIEX_IS_CMD_TIMEDOUT`, records timeout command/action, dumps debug counters and recent command/event histories, wakes synchronous waiters with `-ETIMEDOUT`, optionally triggers device dump, and requests card reset if supported.

## Dependencies

The file includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, and `11n.h`, plus unaligned access helpers. It depends on interface operations (`host_to_card`, `cmdrsp_complete`, `event_complete`, `wakeup`, `card_reset`, `device_dump`, `update_mp_end_port`), workqueues, timers, spinlocks, skb operations, firmware command structures, BSS role helpers, STA/uAP prepare and response handlers, scan cancellation, WMM queues, and 11n reorder flags.

## Integration Points

- Almost every firmware operation in `cfg80211.c`, `debugfs.c`, and other mwifiex modules flows through `mwifiex_send_cmd()`.
- Bus-specific layers integrate through `adapter->if_ops` for USB and non-USB command transport and completion semantics.
- Power-management integration coordinates command queues, host sleep, deep sleep, wakeup events, and sleep-confirm responses.
- Initialization integrates hardware specification response parsing into adapter capabilities, band settings, 11ac/11n support, API versions, antenna count, region code, firmware release, host-MLME availability, and multiport endpoint setup.

## Risks

Command queue correctness depends on careful locking across `cmd_free_q`, `cmd_pending_q`, `mwifiex_cmd_lock`, scan queues, timers, and workqueues. Timeout recovery intentionally sets `curr_cmd` to NULL in one path with a comment warning that response processing assumes it remains valid; this is a concurrency-sensitive area. Transport return handling differs for USB `-EBUSY` cases and can leave skb ownership subtle. Fixed command-buffer sizing requires all appended TLVs to fit. Power-save state transitions can block command execution if sleep state and pending queues diverge. Hardware spec TLV parsing trusts firmware lengths enough that malformed lengths could affect parsing robustness.

## Test/Build Signals

Build signals include all command IDs, response structures, and interface callbacks resolving across STA/uAP/USB/non-USB configurations. Runtime signals include successful command pool allocation/free, no leaked pending commands on unload/reset, scan command queue cancellation, synchronous command wakeups, no spurious command timeouts, successful firmware init/get-hw-spec parsing, correct event dispatch for STA and uAP, host-sleep activation/deactivation events, sleep-confirm state changes, and card reset/device dump invocation on real command timeout.
