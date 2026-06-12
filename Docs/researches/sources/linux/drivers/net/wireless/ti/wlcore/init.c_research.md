# Research: sources/linux/drivers/net/wireless/ti/wlcore/init.c

## Purpose
`init.c` performs common wlcore hardware and per-VIF initialization. It reserves firmware templates, configures global ACX/command settings, applies STA/AP role-specific defaults, initializes rate policies, power-save behavior, beacon/broadcast handling, BA policy, firmware logging, PTA/coexistence, RX/TX memory and interrupts, and enables the firmware data path.

## Important APIs and Data Structures
- Public entry points include `wl1271_init_templates_config()`, `wl1271_init_pta()`, `wl1271_init_energy_detection()`, `wl1271_sta_hw_init()`, `wl1271_ap_init_templates()`, `wl1271_init_ap_rates()`, `wl1271_init_vif_specific()`, and `wl1271_hw_init()`.
- AP template helpers build deauth, null-data, and QoS-null templates for AP mode.
- `wl1271_init_ap_rates()` fills `struct conf_tx_rate_class` entries for AP management, broadcast, and unicast rate policies.
- Per-VIF initialization consumes `struct wl12xx_vif`, `struct conf_tx_ac_category`, and `struct conf_tx_tid` from `wl->conf`.
- Global hardware init sequences many ACX helpers and command helpers, including template reservation, memory configuration, fwlog config, regulatory DFS config, PTA, RX interrupt config, fragmentation, data path enablement, PM config, rate management, and hangover configuration.

## Control Flow
`wl1271_hw_init()` starts with chip-specific `wl->ops->hw_init()`, reserves empty firmware templates, configures memory and firmware logging, applies pending regulatory configuration, initializes coexistence and memory defaults, then sends ACX settings for RX, DCO, TX completion, RX interrupts, energy detection, fragmentation, data path, PM, rate management, and hangover. On late failures it frees `wl->target_mem_map`.

`wl1271_init_vif_specific()` first sets sleep authorization and event masks depending on the first AP/STA role. It then branches into AP or STA role setup, applies PHY configuration, iterates configured AC/TID defaults, configures encryption features, runs post-memory role templates/keepalive changes, applies BA policy, and finally calls chip-specific VIF initialization.

## Dependencies
This file depends on `debug.h`, `init.h`, `wl12xx_80211.h`, `acx.h`, `cmd.h`, `tx.h`, `io.h`, and `hw_ops.h`. It relies heavily on ACX helpers, command template/data-path/fwlog/regdomain helpers, TX rate helpers, mac80211 VIF data, wlcore configuration structures, and chip-specific operation callbacks.

## Integration Points
Hardware init is part of device bringup after firmware loading and before normal operation. Per-VIF init is called when mac80211 roles become active. It directly prepares firmware state expected by command role start, TX/RX paths, beacon handling, AP peer handling, and power-save/event logic.

## Risks
Initialization order is important: templates must reserve firmware memory before later template updates, memory config must precede many ACX operations, and data path enablement must occur after basic RX/TX configuration. `BUG_ON(wl->conf.tx.tid_conf_count != wl->conf.tx.ac_conf_count)` makes malformed config fatal. Partial failures in global init only free `target_mem_map` in the late error path; earlier failures rely on outer teardown. AP rate setup rejects zero basic rates and assumes enough rate policy indexes are allocated.

## Test and Build Signals
Build coverage should include both STA and AP code paths. Runtime success signals include hardware initialization completing without recovery, firmware templates reserved, data path enabled, firmware logger configured when supported, AP/STA VIFs initialized, AP templates installed, rate policies applied, BA policies enabled for STA/AP, and valid debug logs under `DEBUG_BOOT`, `DEBUG_AP`, and ACX/command categories.
