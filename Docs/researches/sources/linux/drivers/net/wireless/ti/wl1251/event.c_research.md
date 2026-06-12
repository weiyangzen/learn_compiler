# Research: sources/linux/drivers/net/wireless/ti/wl1251/event.c

## Purpose
This file implements WL1251 firmware event mailbox handling, event mask programming, event polling, scan-complete notification, power-save report handling, beacon-loss/RSSI notifications, and firmware event acknowledgement.

## Important APIs/Data Structures
- `wl1251_event_handle()` reads one of two event mailboxes, processes its event vector, and ACKs firmware.
- `wl1251_event_process()` masks events and dispatches recognized bits.
- `wl1251_event_scan_complete()` completes mac80211 hardware scans and may return to idle power mode.
- `wl1251_event_ps_report()` retries or clears power-save entry state based on firmware PS status.
- `wl1251_event_wait()` polls both mailbox vectors until a requested event bit appears or timeout expires.
- `wl1251_event_unmask()` programs the firmware mask through ACX.
- `wl1251_event_mbox_config()` reads mailbox base address and derives the second mailbox address.

## Control Flow
Interrupt handling calls `wl1251_event_handle()` with mailbox number A or B. The function validates the mailbox index, allocates a mailbox buffer, reads it from target memory, calls `wl1251_event_process()`, frees the buffer, and triggers `INTR_TRIG_EVENT_ACK` when processing succeeds. Processing computes `events_vector & ~events_mask`, then handles scan completion, BSS loss, PS reports, synchronization timeout, regained BSS, and RSSI threshold transitions. Scan completion calls `ieee80211_scan_completed()` and clears `wl->scanning`; RSSI events call `ieee80211_cqm_rssi_notify()`.

## Dependencies
The file depends on core state in `wl1251.h`, register and IO helpers, event structures/constants from `event.h`, and power-save helpers from `ps.h`. It calls mac80211 scan, beacon-loss, and CQM RSSI notification APIs.

## Integration Points
- Boot configures mailbox pointers and event masks before this file handles interrupts.
- `boot.c` sets `wl->event_mask` and calls `wl1251_event_unmask()`/`wl1251_event_mbox_config()`.
- Power-save state transitions are delegated to `wl1251_ps_set_mode()`.
- mac80211 receives scan completion, beacon loss, and CQM threshold notifications.

## Risks
- Event processing handles only selected event bits; unhandled firmware events are effectively ignored after the mailbox dump.
- Power-save entry retry is capped at three attempts and then logs an error without further recovery here.
- `wl1251_event_wait()` polls both mailbox vectors without ACKing, suitable only for narrow wait use cases.
- Mailbox allocation failure prevents ACK, potentially leaving firmware waiting.

## Test/Build Signals
- Build verifies event constants, mailbox struct layout, IO/register helpers, and mac80211 callback signatures.
- Runtime signals include event debug logs, scan completion, beacon-loss notification, RSSI CQM events, PS retry logs, and event ACK writes.
- Tests should simulate scan complete, PS success/failure, BSS loss/regain, synchronization timeout, and invalid mailbox numbers.
