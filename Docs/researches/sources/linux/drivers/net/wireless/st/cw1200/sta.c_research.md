# Research: sources/linux/drivers/net/wireless/st/cw1200/sta.c

## Purpose
This file implements most CW1200 mac80211 station, IBSS, AP, filtering, security, join/unjoin, BSS change, CQM, power-save, and AP link-management callbacks.

## Important APIs/data structures
It implements mac80211 callbacks declared in `sta.h`: start/stop, interface add/remove/change, config, filter, TX queue config, stats, key programming, RTS threshold, flush, multicast preparation, STA add/remove/notify, BSS changes, AMPDU action, TIM handling, and suspend/resume indications. It also implements WSM callbacks, event handling, SDD parsing, MAC setup, join/unjoin workers, template uploads, AP start/beaconing, and UAPSD/BT coexistence setup.

## Control flow
Start initializes EDCA/UAPSD, MAC address, monitor/passive state, and WSM configuration. Interface add moves from monitor to station/IBSS/mesh/AP; remove resets joins/AP links and keys. BSS changes drive beacon uploads, join decisions, association-mode programming, PM, ERP/HT/CQM updates, and AP starts. Join locks TX, builds a WSM join from BSS/channel/rate data, waits for completion or timeout, uploads keys, and updates filtering. Unjoin resets firmware state, clears event/CQM/association state, and unlocks TX from worker context.

## Dependencies
It depends on mac80211/cfg80211 helpers, firmware/SDD APIs, WSM commands, BH wakeups, TX/RX helpers, queue functions, debug counters, PM stay-awake, and shared state from `cw1200_common`.

## Integration points
`main.c` assigns many functions into `ieee80211_ops` and initializes the work items used here. `scan.c` calls listening/filtering helpers. WSM RX/event paths queue events handled here. PM code calls `cw1200_set_pm`.

## Risks
This is the highest state-machine risk area. Locking crosses `conf_mutex`, scan semaphore, TX lock, event spinlock, and PS spinlock. Delayed unjoin/link-loss interactions with scanning are complex. Key programming must map mac80211 ciphers correctly to WSM structures. AP link ID and multicast power-save masks must stay synchronized with firmware indications.

## Test/build signals
Runtime signals include successful start/stop, interface transitions, scan plus join, association and disassociation, AP beaconing, key add/remove for WEP/TKIP/CCMP/SMS4, CQM RSSI/loss notifications, flush completion, and no TX lock leaks after error paths.
