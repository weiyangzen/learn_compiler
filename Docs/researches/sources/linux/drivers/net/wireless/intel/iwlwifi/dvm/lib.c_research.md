# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/lib.c

## Purpose
`lib.c` contains shared DVM utility logic that does not fit cleanly into one mac80211 callback or startup path. It covers TX power commands, temperature updates, rate conversion, IBSS station management, TX FIFO flushing, advanced BT coexistence, RX chain selection, WoWLAN suspend programming, and guarded firmware command submission wrappers.

## Important APIs/Data Structures
Externally visible functions include `iwlagn_hw_valid_rtc_data_addr()`, `iwlagn_send_tx_power()`, `iwlagn_temperature()`, `iwlagn_hwrate_to_mac80211_idx()`, `iwlagn_manage_ibss_station()`, `iwlagn_txfifo_flush()`, `iwlagn_dev_txfifo_flush()`, `iwlagn_send_advance_bt_config()`, `iwlagn_bt_adjust_rssi_monitor()`, `iwlagn_bt_coex_rssi_monitor()`, `iwlagn_bt_rx_handler_setup()`, `iwlagn_bt_setup_deferred_work()`, `iwlagn_bt_cancel_deferred_work()`, `iwlagn_set_rxon_chain()`, `iwl_toggle_tx_ant()`, WoWLAN helpers under `CONFIG_PM_SLEEP`, `iwl_dvm_send_cmd()`, and `iwl_dvm_send_cmd_pdu()`.

Important internal data includes BT decision lookup tables, `struct wowlan_key_data`, firmware TX power and FIFO flush command structures, RX chain count constants, and WoWLAN command structures for wake filters, patterns, TKIP, CCMP RSC/TSC, and KEK/KCK material.

## Control Flow
TX power sends a dBm command capped to EEPROM-derived half-dBm limits and selects the command version by ucode API. FIFO flush builds queue masks from active contexts, 11n support, and optional caller mask, then sends versioned flush commands.

BT coexistence flow starts by sending a firmware BT config based on device BT parameters, module settings, current traffic state, kill masks, reduced TX power, and full-concurrency mode. BT profile notifications update traffic load, SCO state, RSSI monitoring, reduced-TX-power mode, and ACK/CTS kill masks, then queue follow-up work where needed. RX chain selection uses SMPS, single-chain sufficiency, BT traffic, calibrated active chains, and power state to set `ctx->staging.rx_chain`.

WoWLAN suspend cancels scans, restarts hardware with WoWLAN ucode, replays RXON state, updates power mode, optionally reprograms keys and replay counters, sends D3 config, wake filters, and patterns. Command wrappers reject host commands during RF-kill, CT-kill, firmware error, or absent ucode, and require `priv->mutex` for synchronous commands.

## Dependencies
The file depends on Linux etherdevice, module, scheduler, and mac80211 headers plus `iwl-io.h`, `iwl-agn-hw.h`, `iwl-trans.h`, `iwl-modparams.h`, `dev.h`, and `agn.h`. It calls into station management, scan cancellation, key programming, RXON commit, firmware loading, thermal handling, transport command send, mac80211 RSSI/key APIs, and module parameters.

## Integration Points
`main.c` calls BT setup/cancel helpers, runtime BT config, RX chain update, TX antenna config, and command wrappers. `mac80211.c` calls TX, key, station, aggregation, scan, suspend/resume, and flush-adjacent helpers that depend on this file. `devices.c` points family configs at `iwlagn_temperature()`. `power.c` and RXON commit paths interact through chain updates and `STATUS_POWER_PMI`.

## Risks
BT coexistence combines firmware notifications, workqueues, mac80211 RSSI callbacks, and runtime host commands, so races with scan, teardown, and interface changes are a concern. WoWLAN suspend intentionally unlocks around `ieee80211_iter_keys()` due to lock ordering; errors in that window can leave partially programmed suspend state. Command wrappers returning `-EIO` during RF-kill or firmware error must be handled by callers. RX chain calculations must never produce zero active or idle chains, and BT high-traffic restrictions can reduce throughput.

TX power capping depends on parsed EEPROM values. FIFO flush and queue masks depend on correct hardware queue definitions and ucode API version. WoWLAN key sequence handling must preserve replay protection across suspend.

## Test/Build Signals
Build with `CONFIG_PM_SLEEP` should compile WoWLAN paths; without it, non-suspend utilities remain available. Runtime signals include successful TX power command after association, clean FIFO flush with queues waking afterward, BT coexistence notifications producing SMPS/RSSI changes without scan-time command races, valid RX chain debug output, successful WoWLAN suspend/resume with encrypted networks, and lockdep checks confirming synchronous commands hold `priv->mutex`.
