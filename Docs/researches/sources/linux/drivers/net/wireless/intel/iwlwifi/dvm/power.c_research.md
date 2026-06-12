# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/power.c

## Purpose
`power.c` builds and sends DVM firmware power-table commands. It translates mac80211 power-save state, DTIM period, thermal throttling, WoWLAN, idle state, module parameters, device advanced power management support, BT coexistence, shadow register support, and PCI bus power management into `struct iwl_powertable_cmd`.

## Important APIs/Data Structures
The public APIs are `iwl_power_set_mode()`, `iwl_power_update_mode()`, and `iwl_power_initialize()`. `force_cam` is a module parameter that defaults to true and forces continuously aware mode.

`struct iwl_power_vec_entry` wraps a firmware power command plus a DTIM skip count. Static tables `range_0`, `range_1`, and `range_2` define legacy sleep levels for DTIM ranges; `apm_range_0`, `apm_range_1`, and `apm_range_2` define advanced power-management equivalents.

Internal helpers include `iwl_static_sleep_cmd()`, `iwl_power_sleep_cam_cmd()`, `iwl_set_power()`, and `iwl_power_build_cmd()`.

## Control Flow
`iwl_power_update_mode()` builds a command and passes it to `iwl_power_set_mode()`. Command building first honors `force_cam`, then chooses DTIM period, WoWLAN maximum sleep, idle maximum sleep, thermal-throttle level, CAM when mac80211 PS is disabled, debug override, module `power_level`, or default level 1.

`iwl_static_sleep_cmd()` selects the correct table by DTIM range and `priv->lib->adv_pm`, adjusts sleep intervals to align with DTIM/listen interval limits, applies sleep-over-DTIM, shadow-register, BT SCO, and PCI PM flags, and enforces monotonic/max interval constraints. `iwl_power_set_mode()` avoids duplicate commands unless forced, rejects updates when RF is not ready, stores `sleep_cmd_next`, defers non-forced updates during scans, sets/clears PMI around command send, updates RX chains when chain-noise calibration allows, and records the active command.

## Dependencies
The file depends on Linux kernel/module/slab, mac80211, `iwl-io.h`, `iwl-debug.h`, `iwl-trans.h`, `iwl-modparams.h`, `dev.h`, `agn.h`, `commands.h`, and `power.h`. It uses `iwl_dvm_send_cmd_pdu()`, `iwl_dvm_set_pmi()`, `iwl_update_chain_flags()`, `iwl_is_ready_rf()`, `iwl_advanced_bt_coexist()`, and thermal helpers from `tt.h`.

## Integration Points
`main.c` calls `iwl_power_initialize()` during startup and `iwl_power_update_mode()` after firmware alive. `lib.c` calls power update in the WoWLAN suspend path. mac80211 config changes outside this file alter `hw->conf.flags` and `ps_dtim_period`, which this file consumes. RX chain selection in `lib.c` responds to PMI status changes triggered here.

## Risks
The default `force_cam=true` disables power saving unless changed, which can hide bugs in low-power paths but increase power use. Scan deferral means `sleep_cmd_next` must be applied later by scan completion code outside this file. Sleep interval math must preserve firmware constraints, DTIM alignment, and max listen interval. Updating RX chains while chain-noise calibration is active is intentionally suppressed; doing it at the wrong time may disturb calibration.

Command sending assumes `priv->mutex` is held, enforced by lockdep in `iwl_power_set_mode()`. Power flags interact with BT SCO, shadow registers, PCI PM, thermal throttling, WoWLAN, and firmware readiness, so regressions can appear as association latency, missed beacons, or firmware asserts.

## Test/Build Signals
Build signals include valid table initializers for legacy and advanced PM command layouts. Runtime signals include successful `POWER_TABLE_CMD` after alive, no command during RF-kill/firmware error, correct scan-time deferral, PMI bit transitions, RX chain updates after power changes, stable behavior with `force_cam=0`, module `power_level` values, thermal low-power states, WoWLAN suspend, and bus PM support.
