# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/debugfs.c

## Purpose
This file implements MT7996 debugfs controls and reports for firmware logging, system error recovery, radar test triggering, RDD monitoring, TX/beamforming stats, hardware/software queues, TWT flows, RF register access, and per-station fixed-rate control.

## Important APIs/Data Structures
Important APIs include `mt7996_init_debugfs()`, `mt7996_debugfs_rx_fw_monitor()`, `mt7996_debugfs_rx_log()`, `mt7996_sta_add_debugfs()`, and `mt7996_link_sta_add_debugfs()`. It defines debugfs file operations for implicit TXBF, SER recovery, firmware debug WM/WA/bin logging, radar trigger, queue/stat show files, RF register access, and fixed rate. It uses relayfs via `relay_open()` and `relay_reserve()` for binary firmware logs.

## Control Flow
Debugfs init registers global files under the mt76 debugfs directory. SER write parses `<band>,<value>` and either queries, enables/triggers recovery levels, forces full reset, or triggers firmware assert. Firmware debug setters configure MCU log routing and optional relay logging. TX stats update per-phy MIBs, print AMPDU/PER/beamforming/AMSDU data. Queue readers inspect PLE/PSE registers and per-station queues. Radar trigger validates channel/DFS state before sending an RDD emulate command. Per-link fixed-rate write parses ten rate parameters, dereferences the station link under the mt76 mutex, and sends MCU fixed-rate control.

## Dependencies
It depends on debugfs, relayfs, mac80211 debugfs, MT7996 MCU/MAC/eeprom/register helpers, cfg80211 DFS checks, mt76 queue/debugfs helpers, and RCU station iteration.

## Integration Points
`mt7996_init_debugfs()` is called during device setup. Firmware RX paths can pass log packets to `mt7996_debugfs_rx_fw_monitor()` or `mt7996_debugfs_rx_log()`. mac80211 station/link debugfs callbacks use the per-station helpers under `CONFIG_MAC80211_DEBUGFS`.

## Risks
Several debugfs writes are powerful test knobs, including firmware crash and full recovery triggers. Input parsing must reject oversized or malformed buffers. Relay logging depends on buffer availability. Queue readers and fixed-rate controls require valid station/link lifetime and correct RCU/mutex use.

## Test/Build Signals
Build signals include `RELAY` and optional `CONFIG_MAC80211_DEBUGFS`. Runtime signals include created debugfs files, readable stats/queues, firmware logs appearing in relayfs, SER commands returning expected errors/success, and fixed-rate control only accepting valid input.
