# Research: sources/linux/drivers/net/wireless/ti/wlcore/event.c

## Purpose
`event.c` handles wlcore firmware events after mailbox interrupts. It processes firmware logger data, RSSI threshold triggers, BA constraints, channel switch completion, dummy packets, AP station disconnect conditions, ROC completion, beacon loss, event mask programming, and mailbox read/ack flow.

## Important APIs and Data Structures
- `wlcore_event_fw_logger()` reads and drains the wl18xx SDIO firmware log ring described by `struct fw_logger_information`.
- Event callbacks exported to chip-specific mailbox parsers include `wlcore_event_rssi_trigger()`, `wlcore_event_soft_gemini_sense()`, `wlcore_event_sched_scan_completed()`, `wlcore_event_ba_rx_constraint()`, `wlcore_event_channel_switch()`, `wlcore_event_dummy_packet()`, `wlcore_event_max_tx_failure()`, `wlcore_event_inactive_sta()`, `wlcore_event_roc_complete()`, and `wlcore_event_beacon_loss()`.
- `wl1271_event_unmask()` applies `wl->event_mask` through `wl1271_acx_event_mbox_mask()`.
- `wl1271_event_handle()` reads one of two mailbox buffers and delegates parsing/acknowledgement to `wl->ops`.

## Control Flow
When an event interrupt identifies a mailbox index, `wl1271_event_handle()` validates the mailbox number, reads `wl->mbox_size` bytes from `wl->mbox_ptr[mbox_num]` into `wl->mbox`, calls chip-specific `process_mailbox_events()`, then calls chip-specific `ack_event()`.

Individual event callbacks translate firmware state into mac80211 actions. RSSI events notify CQM threshold changes only when the high/low state changes. BA constraint events update per-VIF BA allowance and stop active RX BA sessions if disallowed. Channel switch events complete STA or AP CSA flows and clear `WLVIF_FLAG_CS_PROGRESS`. Beacon loss queues connection-loss work or reports immediate loss for P2P. Max-TX/inactive-STA events find AP peers by HLID and report low ACKs.

The firmware logger path reads a fixed firmware memory buffer, validates the read pointer against the ring bounds, copies one or two ring segments to `wl12xx_copy_fwlog()`, and writes back the updated read pointer.

## Dependencies
The file depends on `wlcore.h`, `debug.h`, `io.h`, `event.h`, `ps.h`, `scan.h`, `wl12xx_80211.h`, and `hw_ops.h`. It integrates with mac80211 notifications, wlcore IO, ACX event masking, TX dummy packet generation, RX streaming recalculation, and chip-specific mailbox operations.

## Integration Points
Chip-specific event parsers call the exported event helpers after decoding firmware mailbox bits. Command code waits for selected event completions through `wl->ops->wait_for_event`. Init and VIF setup adjust event masks, and debug/logging paths consume firmware logger output copied here.

## Risks
Firmware logger pointer validation protects against out-of-bounds reads, but stale or corrupted firmware metadata can still drop logs. Event callbacks assume role and HLID bitmaps are synchronized with command/link state; stale maps can notify the wrong VIF or miss cleanup. Beacon-loss delay multiplies two config fields, so bad configuration can produce surprising timing. `wl1271_event_handle()` trusts chip-specific parsing for mailbox format correctness.

## Test and Build Signals
Build validation requires exported event helpers to match chip-specific parser calls. Runtime signals include successful mailbox read/ack cycles, CQM RSSI notifications, scheduled scan stopped notifications, CSA completion, BA session teardown under constraints, low-ACK reports for AP peers, connection loss reports on beacon loss, ROC readiness notification, and firmware log bytes reaching the fwlog consumer.
