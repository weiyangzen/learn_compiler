# Research: sources/linux/drivers/net/wireless/ath/carl9170/main.c

## Purpose

`main.c` is the mac80211-facing core of the CARL9170 driver. It defines supported rates/channels/HT capabilities, implements `ieee80211_ops`, manages lifecycle start/stop/restart, VIF bookkeeping, power save, survey stats, hardware crypto policy, AMPDU state, EEPROM parsing, optional WPS/HWRNG support, registration, and final cleanup.

## Important APIs and data structures

- Module parameters: `nohwcrypt` disables hardware crypto; `noht` disables AMPDU aggregation.
- Rate/channel tables: `__carl9170_ratetable`, `carl9170_2ghz_chantable`, `carl9170_5ghz_chantable`, and supported band structures.
- Lifecycle functions: `carl9170_op_start()`, `carl9170_op_stop()`, `carl9170_restart()`, `carl9170_restart_work()`, `carl9170_register()`, `carl9170_unregister()`, and `carl9170_free()`.
- VIF and BSS handlers: `carl9170_op_add_interface()`, `carl9170_op_remove_interface()`, `carl9170_op_bss_info_changed()`.
- Config/filter/key/stat handlers: `carl9170_op_config()`, `carl9170_op_configure_filter()`, `carl9170_op_set_key()`, `carl9170_op_get_survey()`, and `carl9170_op_get_stats()`.
- AMPDU handlers: `carl9170_op_sta_add()`, `carl9170_op_sta_remove()`, `carl9170_op_ampdu_action()`, `carl9170_ampdu_gc()`, and `carl9170_ampdu_work()`.
- Allocation/EEPROM: `carl9170_alloc()`, `carl9170_read_eeprom()`, and `carl9170_parse_eeprom()`.

## Control flow

Allocation creates `ieee80211_hw`, initializes locks, queues, work items, VIF state, HT/mac80211 capability flags, and RX failover storage. Registration allocates the firmware memory bitmap, reads and parses EEPROM, initializes regulatory state, prepares VIF private slots, registers with mac80211, then enables debugfs, LEDs, optional WPS, and optional HWRNG.

mac80211 start locks `ar->mutex`, resets queue/bookkeeping state, opens USB, initializes MAC/QoS/RX filter/DMA, clears the key cache, marks the device started, schedules survey work, and wakes queues. Stop transitions back to idle, stops queues and DMA, stops USB, zaps queued state, and cancels workers. Restart coalesces repeated restart requests, stops queues, tries USB restart, then invokes `ieee80211_restart_hw()` or falls back to USB reset.

Config and BSS callbacks translate mac80211 changes into PHY/MAC operations: channel changes update survey data, call `carl9170_set_channel()`, then refresh dynamic SIFS/RTS/CTS; BSS changes update beacons, beacon timers, BSSID, association AID, slot time, and basic rates. Key callbacks decide whether hardware offload is allowed and otherwise force software decryption.

## Dependencies

- Internal files: `cmd.h`, `hw.h`, `carl9170.h`, plus functions implemented in USB, TX/RX, beacon, MAC, PHY, LED, debugfs, and command modules.
- Kernel subsystems: mac80211, cfg80211, ath regulatory helpers, workqueues, RCU, SKB queues, hwrng, input, LED class, completions, and device-managed allocation.
- Firmware-derived fields from `fw.c` and EEPROM-derived fields from `eeprom.h`.

## Integration points

- `carl9170_ops` is the driver contract with mac80211.
- `phy.c` is invoked for channel changes and noise-floor/survey data.
- `mac.c` is invoked for all MAC register programming, operating mode, QoS, beacon timers, keys, and TPC.
- `debug.c` and `led.c` are registered/unregistered from the lifecycle paths.
- USB and command transport must be initialized before register/firmware command operations in start and registration.

## Risks

- VIF management relies on one main interface plus ACK-table slave interfaces. RCU list order, bitmap allocation, and rollback paths must stay consistent.
- Queue cleanup touches AMPDU lists, TX pending/status queues, CAB/beacon state, memory bitmaps, and atomics. Missed cleanup can stall flushes or leak SKBs.
- Restart can race with user operations and disconnect paths; state checks, pending restart coalescing, and worker cancellation are critical.
- Hardware crypto offload is intentionally conservative. Multi-network, P2P, and non-station/AP cases force software paths to avoid unsupported key behavior.
- Channel tables must remain synchronized with `phy.c` dynamic frequency parameter table through `hw_value` indexes.

## Test and build signals

- Build variants should cover `CONFIG_CARL9170_DEBUGFS`, `CONFIG_CARL9170_LEDS`, `CONFIG_CARL9170_WPC`, `CONFIG_CARL9170_HWRNG`, and `noht`/`nohwcrypt` module parameter behavior.
- Runtime smoke tests: firmware parse, EEPROM read, `ieee80211_register_hw()`, start/stop, station association, AP/IBSS where firmware supports beaconing, channel changes, power-save toggles, key install/remove, AMPDU start/stop, survey reads, restart recovery, and unregister/free.
- Important failure signals are WARNs in VIF/AMPDU paths, stuck TX flush completion, repeated PHY channel failures, and failed USB restart falling back to reset.
