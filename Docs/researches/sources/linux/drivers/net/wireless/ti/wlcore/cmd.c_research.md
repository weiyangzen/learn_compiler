# Research: sources/linux/drivers/net/wireless/ti/wlcore/cmd.c

## Purpose
`cmd.c` is the wlcore firmware command implementation. It formats command mailbox payloads, writes them through wlcore IO, triggers firmware execution, waits for command completion or selected event completions, and updates wlcore driver state for roles, links, templates, keys, regulatory DFS configuration, firmware logging, remain-on-channel, and peer management.

## Important APIs and Data Structures
- `wl1271_cmd_send()` is the exported success-only command wrapper. Internally it uses `wlcore_cmd_send_failsafe()` and `__wlcore_cmd_send()`.
- `wl1271_cmd_interrogate()`, `wl1271_cmd_configure()`, and `wlcore_cmd_configure_failsafe()` wrap ACX read/write operations by filling `struct acx_header`.
- Role APIs include `wl12xx_cmd_role_enable()`, `wl12xx_cmd_role_disable()`, `wl12xx_cmd_role_start_sta()`, `wl12xx_cmd_role_start_ap()`, `wl12xx_cmd_role_start_ibss()`, and stop equivalents.
- Link bookkeeping is handled by `wl12xx_allocate_link()` and `wl12xx_free_link()` over `wl->links_map`, `wlvif->links_map`, `wl->session_ids`, `wl->links[]`, and `wl->active_link_count`.
- Template and frame builders use `wl1271_cmd_template_set()` with mac80211 helpers such as `ieee80211_nullfunc_get()`, `ieee80211_pspoll_get()`, `ieee80211_probereq_get()`, and manually assembled ARP/QoS templates.
- Security commands use `struct wl1271_cmd_set_keys` and firmware key actions/types from `cmd.h`.
- Peer/AP commands use `struct wl12xx_cmd_add_peer`, `struct wl12xx_cmd_remove_peer`, `struct wl12xx_cmd_set_peer_state`, and firmware wait events via `wl->ops->wait_for_event`.

## Control Flow
The main command path writes a command buffer to `wl->cmd_box_addr`, invokes `wl->ops->trigger_cmd()`, polls `REG_INTERRUPT_NO_CLEAR` until `WL1271_ACX_INTR_CMD_COMPLETE`, reads the response/status from the command box, acknowledges with `REG_INTERRUPT_ACK`, and returns the firmware status. Invalid statuses and transport errors queue recovery work.

Role setup allocates or validates a role ID, allocates host link IDs when needed, fills a role-start union for STA/AP/IBSS/device mode, sends `CMD_ROLE_START`, and rolls back link state on errors. Role shutdown sends `CMD_ROLE_STOP`/`CMD_ROLE_DISABLE` and frees link state after successful firmware acknowledgement.

Template builders construct or reserve firmware templates, then send `CMD_SET_TEMPLATE`. Key paths populate `CMD_SET_KEYS`, including TKIP MIC reordering for firmware layout. Regulatory configuration builds a channel bitmap from pending channels plus currently allowed wiphy channels, sends `CMD_DFS_CHANNEL_CONFIG`, waits for `WLCORE_EVENT_DFS_CONFIG_COMPLETE`, and commits the bitmap only on success. ROC helpers send start/cancel commands and maintain `wl->roc_map`.

## Dependencies
This file depends on `wlcore.h`, `debug.h`, `io.h`, `acx.h`, `wl12xx_80211.h`, `cmd.h`, `event.h`, `tx.h`, and `hw_ops.h`. It calls wlcore IO helpers, ACX configuration helpers, mac80211 frame constructors/notifications, rate helpers, runtime PM, and chip-specific operations in `wl->ops`.

## Integration Points
`init.c` uses template, data path, firmware logger, and regulatory command helpers during hardware initialization. mac80211-facing connection, AP, scan, key, and remain-on-channel code call these commands to synchronize wlcore state with firmware. Event handling feeds back into command flows through `wait_for_event`, especially peer removal and DFS configuration.

## Risks
Mailbox commands require DMA-safe, 4-byte-aligned buffers and correct firmware struct packing; size or endian mistakes can corrupt command interpretation. Link allocation/freeing touches TX-visible bitmaps under `wl_lock`, so missed cleanup can leak HLIDs or break TX scheduling. Some paths accept firmware event timeout behavior as non-fatal, while other errors queue recovery; changing this distinction can cause unnecessary resets or stale state. `wl12xx_cmd_channel_switch()` is declared in the header but not implemented in this file, so callers must depend on another variant implementation or conditional build behavior.

## Test and Build Signals
Build coverage should include wlcore with TI wl12xx/wl18xx variants enabled so command declarations, packed structs, and exported symbols are checked. Runtime signals include successful firmware boot, role start/stop, association/AP bringup, key installation, scheduled scan probe templates, ROC completion, and DFS/channel-domain configuration events. Useful diagnostics are `DEBUG_CMD`, `DEBUG_SCAN`, `DEBUG_CRYPT`, and recovery work scheduling after command errors.
