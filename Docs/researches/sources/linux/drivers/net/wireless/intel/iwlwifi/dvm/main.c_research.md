# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/main.c

## Purpose
`main.c` is the DVM op-mode core. It registers the `iwldvm` op-mode, selects per-family DVM configuration, initializes transport/mac80211/private state, reads and parses EEPROM, starts and stops runtime firmware, manages workqueues and timers, handles firmware alive/error paths, dumps firmware logs, maps transport queues to mac80211 queues, and supplies `struct iwl_op_mode_ops`.

## Important APIs/Data Structures
The central op-mode callbacks are in `iwl_dvm_ops`: `.start`, `.stop`, `.rx`, `.queue_full`, `.queue_not_full`, `.hw_rf_kill`, `.free_skb`, `.nic_error`, `.sw_reset`, `.nic_config`, and `.wimax_active`. Module entry/exit are `iwl_init()` and `iwl_exit()`.

Important exported or shared functions include `iwl_update_chain_flags()`, `iwlagn_send_beacon_cmd()`, `iwl_send_statistics_request()`, `iwl_alive_start()`, `iwl_down()`, `iwlagn_prepare_restart()`, `iwl_cancel_deferred_work()`, `iwl_dump_nic_event_log()`, and `iwlagn_lift_passive_no_rx()`.

The file defines firmware command-name tables, queue/FIFO mappings for BSS and PAN contexts, firmware error description tables, continuous event-log tracing helpers, deferred work callbacks, and timers for statistics and ucode trace.

## Control Flow
Module initialization registers rate control and the DVM op-mode. Op-mode start allocates mac80211 hardware/private storage, selects `priv->lib` by device family, configures transport command metadata and RX buffer size, enters op-mode, starts hardware, reads EEPROM, stops hardware, parses NVM, validates versions and SKU data, sets MAC addresses and hardware parameters, initializes queue mappings/private state/workqueues/RX handlers/power/thermal/debugfs, initializes RXON contexts, and registers with mac80211.

When mac80211 starts the device, firmware alive handling runs through `iwl_alive_start()`: it sets `STATUS_ALIVE`, starts optional event tracing, configures BT coexistence, sends runtime calibration config, wakes queues, configures TX antennas, initializes or repairs RXON state, sets `STATUS_READY`, commits RXON, configures CT-kill, and updates power mode.

Shutdown through `iwl_down()` cancels scans, marks exit pending, clears firmware and driver station state, resets BT fields, stops mac80211 queues, marks ucode unloaded, stops transport, clears most status bits, and frees beacon SKBs. Firmware errors dump logs, abort notification waits, throttle restart loops, and queue restart work if enabled.

## Dependencies
The file depends on Linux module/init/workqueue/timer/network headers, mac80211, and iwlwifi headers `iwl-nvm-utils.h`, `iwl-io.h`, `iwl-trans.h`, `iwl-op-mode.h`, `iwl-drv.h`, `iwl-modparams.h`, `iwl-prph.h`, `dev.h`, `calib.h`, and `agn.h`. It integrates with EEPROM parsing, device configs, transport, firmware loading, RX dispatch, scan, calibration, thermal throttling, power, BT coexistence, debugfs, rate control, and mac80211 registration.

## Integration Points
The transport layer enters this code through op-mode registration and callbacks. mac80211 reaches it indirectly through `mac80211.c` start/stop and restart paths. Firmware notifications and command names are coordinated with RX dispatch and debug output. Device-family callbacks from `devices.c` are used for NIC config, channel switch, thermal handling, and hardware params. `lib.c` supplies command wrappers, BT config, TX FIFO flush, and RX chain selection.

## Risks
Probe/startup has many ordered resource dependencies: hardware must be started for EEPROM access, stopped before normal runtime load, parsed NVM must be valid before hardware params and mac80211 registration, and workqueues must be destroyed only after unregister/stop paths can no longer queue work. Error unwind labels must free exactly the resources already acquired.

Firmware error recovery is sensitive to restart loops, status bits, workqueue flushing, and mac80211 reconfiguration. Event-log reading touches device SRAM and must validate pointers/capacity. Queue stop/wake accounting uses atomic counts and queue mapping arrays; mismatches can leave queues stopped or wake invalid mac80211 queues. Beacon update owns cached SKBs and command buffers under `priv->mutex`.

## Test/Build Signals
Build signals include successful module compilation and command-name table consistency. Runtime signals include op-mode registration, successful probe through EEPROM/NVM/mac80211 registration, firmware alive reaching `STATUS_READY`, queues waking, CT-kill and BT config commands succeeding, clean stop/unload without workqueue use-after-free, firmware error logs on assert, controlled restart behavior, and no queue stop-count underflow or lockdep warnings.
