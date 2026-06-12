# Research: sources/linux/drivers/net/wireless/silabs/wfx/sta.c

## Purpose
`sta.c` implements most WFX mac80211 operations for interfaces, association, AP mode, BSS changes, power save, filters, station link mapping, TIM/CAB handling, channel contexts, suspend/resume, and reset.

## Important APIs/Data Structures
Public callbacks include start/stop, config, filter configuration, interface add/remove, AP start/stop, IBSS join/leave, `conf_tx`, BSS changes, station add/remove, set TIM, AMPDU action, channel-context assignment, suspend/resume/wakeup, RSSI events, PM updates, and reset. `struct wfx_sta_priv` stores per-station link and VIF IDs.

## Control Flow
Interface add initializes VIF work/completions/queues/policies, assigns firmware interface ID, sets MAC address, and configures Block Ack policy based on combo mode. BSS changes trigger join/reset/finalize, beacon template upload, beacon filtering, ARP filtering, keepalive, ERP, CQM, TX power, and PS updates. AP mode uploads beacon/probe templates and starts firmware BSS; station mode issues join commands and finalizes association after mac80211 reports association.

## Dependencies
It depends on mac80211, WFX core helpers, HIF TX/MIB APIs, scan/queue/key/debug headers, and firmware API version checks.

## Integration Points
`main.c` registers these callbacks in `ieee80211_ops`; `hif_rx.c` calls RSSI, PM, suspend/resume, and beacon-loss paths.

## Risks
Configuration is serialized by `conf_mutex`, while scan and TX locks interact with join/reset. Combo-mode Block Ack policy, CAB after-DTIM state, and power-save decisions are easy to regress. Some callbacks are intentionally no-ops but must satisfy mac80211 contracts.

## Test/Build Signals
Signals include STA association/disassociation, AP start/stop, IBSS, CQM RSSI events, beacon loss reporting, U-APSD/dynamic PS, channel assignment, multicast TIM updates, and suspend/resume tests.
