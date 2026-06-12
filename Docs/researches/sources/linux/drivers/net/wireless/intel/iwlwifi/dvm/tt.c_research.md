# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/tt.c

## Purpose

This file implements DVM thermal throttling for legacy Intel iwlwifi devices. It translates device temperature and card-state notifications into thermal index state changes, power-mode adjustments, HT/antenna restrictions, critical-temperature kill entry/exit handling, and queue stop/wake behavior.

## Important APIs/data structures

- Public entry points are `iwl_tt_initialize()`, `iwl_tt_exit()`, `iwl_tt_handler()`, `iwl_tt_enter_ct_kill()`, `iwl_tt_exit_ct_kill()`, `iwl_tt_current_power_mode()`, `iwl_tt_is_low_power_state()`, `iwl_ht_enabled()`, and `iwl_tx_ant_restriction()`.
- `tt_range_0` through `tt_range_3` encode the advanced thermal state transition table.
- `restriction_range` maps each thermal state to allowed TX/RX streams and HT enablement.
- `ct_kill_exit_tm`, `ct_kill_waiting_tm`, `tt_work`, `ct_enter`, and `ct_exit` provide deferred and timed thermal processing.

## Control flow

Initialization clears `priv->thermal_throttle`, installs timers/work items, and either allocates advanced transition/restriction tables or falls back to legacy thresholds. Regular temperature updates queue `tt_work`, which dispatches to `iwl_legacy_tt_handler()` or `iwl_advance_tt_handler()`. Legacy mode maps temperatures directly to `IWL_TI_0`, `IWL_TI_1`, `IWL_TI_2`, or `IWL_TI_CT_KILL`; advanced mode walks the current state's transition table. State changes update `tt_power_mode`, optionally disable HT in RXON staging, call `iwl_power_update_mode()`, and stop or wake mac80211 queues on CT kill transitions. CT-kill entry can be delayed by a short waiting timer unless forced by firmware card-state notification; CT-kill exit periodically toggles a CSR bit to wake firmware for temperature checks.

## Dependencies

The code depends on DVM private state in `struct iwl_priv`, `commands.h` thermal constants, transport CSR accessors from `iwl-io.h`, mac80211 queue control, timers, workqueues, and power/RXON helpers declared through `agn.h` and `dev.h`.

## Integration points

Temperature updates and card-state notifications call these helpers from the broader DVM receive/statistics flow. Power management consumes `tt_power_mode`; RXON setup and transmit path consume HT and antenna restrictions; mac80211 observes CT kill as stopped queues.

## Risks

Incorrect state restoration after `iwl_power_update_mode()` failure can leave the driver marked out of CT kill while queues remain stopped. The advanced tables are heap allocated, so initialization fallback and teardown must keep `advanced_tt` and pointers consistent. Timer/work cancellation is required during driver exit to avoid callbacks touching released `priv` state.

## Test/build signals

Build coverage requires `CONFIG_IWLWIFI` DVM objects to compile with timer and workqueue APIs. Runtime signals include `IWL_DEBUG_TEMP` state-change logs, stopped queues during CT kill, resumed queues after firmware card-state clear, and correct HT/antenna restrictions while temperatures cross the documented thresholds.
