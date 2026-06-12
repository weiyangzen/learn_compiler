# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/dev.h

## Purpose
`dev.h` is the central implementation-private header for the Intel iwlwifi DVM op-mode. It collects driver-local constants, shared state structures, calibration state, RXON context state, per-station/per-interface private data, and prototypes that tie the DVM implementation files together. It explicitly separates driver implementation definitions from firmware command ABI definitions, which live in `commands.h`.

## Important APIs/Data Structures
The primary data structure is `struct iwl_priv`, which is the DVM driver's per-device state container. It owns transport and firmware pointers, mac80211 hardware state, firmware status bits, queue mappings, RX handlers, scan state, calibration data, power and thermal managers, station tables, BT coexistence state, work items, timers, EEPROM/NVM data, LED state, WoWLAN rekey data, firmware event-log pointers, and the currently loaded ucode type.

`struct iwl_rxon_context` represents a firmware RXON context. It tracks the owning `ieee80211_vif`, AC-to-queue/FIFO mappings, active and staging RXON commands, timing/QoS/WEP command IDs, station IDs, interface mode capabilities, HT state, beacon interval, and context identity.

Station-related structures include `struct iwl_station_entry`, `struct iwl_station_priv`, `struct iwl_tid_data`, and `struct iwl_ht_agg`. Together they model firmware station entries, mac80211 station private state, per-TID sequence tracking, and the aggregation state machine.

Calibration structures include `struct iwl_sensitivity_ranges`, `struct iwl_sensitivity_data`, and `struct iwl_chain_noise_data`. Device-family configuration is expressed by `struct iwl_dvm_cfg` and BT coexistence details by `struct iwl_dvm_bt_params`.

Inline helpers include `iwl_rxon_ctx_from_vif()`, `iwl_is_associated_ctx()`, `iwl_is_associated()`, and `iwl_is_any_associated()`. The `for_each_context()` macro iterates valid RXON contexts according to `priv->valid_contexts`.

## Control Flow
This header does not implement long control flows, but it defines the state transitions that other files operate on. mac80211 interface callbacks attach `struct iwl_vif_priv` to `struct iwl_rxon_context`; firmware startup and RXON commit code update each context's `staging` and `active` images; station and aggregation code mutate station/TID structures under locking; calibration, BT, power, and thermal paths read and write fields inside `struct iwl_priv`.

Status bits in `priv->status` gate command sending, power changes, scanning, firmware error recovery, RF-kill, CT-kill, and shutdown. The context iteration macro makes many runtime paths apply the same operation to BSS and, when available, PAN contexts.

## Dependencies
The header depends on Linux kernel primitives (`interrupt.h`, `wait.h`, `leds.h`, `slab.h`, `mutex.h`) and iwlwifi transport/firmware headers such as `fw/img.h`, `iwl-nvm-utils.h`, `iwl-csr.h`, `iwl-debug.h`, `iwl-agn-hw.h`, `iwl-op-mode.h`, `fw/notif-wait.h`, and `iwl-trans.h`. It also includes local DVM headers `led.h`, `power.h`, `rs.h`, and `tt.h`.

Many types referenced here are firmware command or mac80211 types, including `struct iwl_rxon_cmd`, `struct iwl_qosparam_cmd`, `struct iwl_powertable_cmd`, `struct ieee80211_hw`, `struct ieee80211_vif`, and `struct ieee80211_sta`.

## Integration Points
`struct iwl_priv` is embedded behind `struct iwl_op_mode` in `iwl_alloc_all()` and is recovered with `IWL_OP_MODE_GET_DVM()` or `IWL_MAC80211_GET_DVM()`. `main.c` initializes most global fields and work items. `mac80211.c` fills per-vif/per-station private data. `devices.c` supplies `struct iwl_dvm_cfg` instances. `power.c`, `led.c`, `lib.c`, EEPROM parsing, scan, station, RX, TX, rate scaling, thermal, and calibration code all share this state.

## Risks
The main risk is shared mutable state spread across interrupt, workqueue, timer, mac80211, and transport contexts. Correct lock discipline is essential: station data needs `sta_lock`, most firmware configuration paths need `priv->mutex`, and statistics temperature updates use `statistics.lock`. RXON `active` is declared `const` to discourage casual mutation, but several paths intentionally cast through it, so staging/active consistency is a key invariant.

The `for_each_context()` macro depends on `ctxid` and `valid_contexts` being initialized consistently. Queue arrays and status bit arithmetic assume hardware queue counts fit the storage width. Optional `CONFIG_IWLWIFI_LEDS`, `CONFIG_IWLWIFI_DEBUGFS`, and `CONFIG_PM_SLEEP` fields change layout and build coverage.

## Test/Build Signals
Useful build signals include successful compilation with and without `CONFIG_IWLWIFI_LEDS`, `CONFIG_PM_SLEEP`, `CONFIG_IWLWIFI_DEBUGFS`, and debug options. Runtime signals include clean mac80211 registration, successful firmware alive handling, stable interface add/remove, station add/remove, aggregation start/stop, scan completion, suspend/resume, and absence of lockdep warnings around `priv->mutex`, `sta_lock`, and `statistics.lock`.
