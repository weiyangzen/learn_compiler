# Research: sources/linux/drivers/net/wireless/ath/ath9k/ani.c

## Purpose

This file implements ath9k Adaptive Noise Immunity control. It monitors hardware PHY error counters and listen time, adjusts OFDM and CCK noise immunity levels, controls spur immunity, FIR step, weak signal detection, and MRC CCK settings, and manages MIB counter enable/disable/restart behavior.

## Important APIs/Data Structures

- `ofdm_level_table` maps OFDM immunity levels to spur immunity, FIR step, and weak-signal-detection settings.
- `cck_level_table` maps CCK immunity levels to FIR step and MRC CCK state.
- `ath9k_hw_ani_init()` initializes ANI thresholds, state defaults, period/poll interval, restarts counters, and enables MIB counters.
- `ath9k_ani_reset()` restores default or historical immunity levels on reset/channel changes and restarts ANI counters.
- `ath9k_hw_ani_monitor()` is the exported periodic monitor that reads counters, computes error rates, raises or lowers immunity, and restarts counters after adjustments.
- `ath9k_enable_mib_counters()` and `ath9k_hw_disable_mib_counters()` program hardware MIB/PHY error counter behavior.
- Internal helpers include `ath9k_hw_set_ofdm_nil()`, `ath9k_hw_set_cck_nil()`, `ath9k_hw_ani_read_counters()`, and `ath9k_ani_restart()`.

## Control Flow

Initialization starts in `ath9k_hw_ani_init()`, which sets high/low OFDM and CCK trigger thresholds based on chip generation, initializes ANI state to INI-matching defaults, sets the ANI period and poll interval, restarts PHY error counters, and enables MIB counters. Reset or channel-change handling calls `ath9k_ani_reset()`, which chooses default levels during scanning or AP/non-STA modes and otherwise preserves historical station/ad-hoc levels before programming OFDM and CCK settings.

Periodic monitoring calls `ath9k_hw_ani_monitor()`. It reads listen time and PHY counters through `ath9k_hw_ani_read_counters()`. If listen time is invalid, counters restart and monitoring stops for that interval. Otherwise, OFDM and CCK error rates are computed as errors per second. When listen time exceeds `ah->aniperiod`, low error rates lower immunity, high OFDM error rates raise OFDM immunity, and high CCK error rates raise CCK immunity. Any adjustment toggles the OFDM/CCK lowering turn state as appropriate and restarts counters.

Programming OFDM/CCK levels flows through `ath9k_hw_set_ofdm_nil()` and `ath9k_hw_set_cck_nil()`. Those helpers clamp levels for AR9100 and low RSSI cases, consult the level tables, and call `ath9k_hw_ani_control()` for the concrete register-level changes. Newer chipsets also adjust OFDM trigger thresholds when moving above or below INI default levels.

## Dependencies

The file includes `hw.h` and `hw-ops.h` and uses Linux kernel/export headers. It depends on register macros such as `AR_PHY_ERR_1`, `AR_PHY_ERR_2`, `AR_PHY_ERR_MASK_*`, `AR_MIBC`, `AR_FILT_OFDM`, and `AR_FILT_CCK`; chip revision predicates such as `AR_SREV_9300_20_OR_LATER()`, `AR_SREV_9100()`, `AR_SREV_9485()`, `AR_SREV_9565()`, and `AR_SREV_9561()`; common cycle-counter helpers; and the hardware operation `ath9k_hw_ani_control()`.

## Integration Points

`ani.c` is part of `ath9k_hw-y`, so it is shared by the main ath9k and ath9k_htc variants through the hardware layer. `ath9k_hw_ani_monitor()` is exported and called by higher-level link/HTC maintenance code. `ath9k_hw_disable_mib_counters()` is exported for hardware teardown/reset flows. State is stored in `ah->ani`, thresholds in `ah->config`, stats in `ah->stats`, and MIB totals in `ah->ah_mibStats`.

## Risks

- ANI decisions depend on valid listen time; negative or zero listen time triggers a restart and can hide real error trends.
- Register counters are accumulated and then reset; incorrect restart timing can overcount, undercount, or delay adaptation.
- Chip revision conditionals are critical. Enabling weak signal detection, MRC CCK, or low default levels on unsupported hardware can degrade reception.
- RSSI thresholds affect CCK clamping and OFDM weak-signal detection; bad `avgbrssi` can push immunity in the wrong direction.
- The OFDM and CCK level tables are relative to INI defaults. If INI settings change without table review, the intended default/no-change level may drift.

## Test/Build Signals

Build signals include successful compilation into `ath9k_hw.o` and successful exports of monitor/disable functions. Runtime signals include ANI debug logs showing listen time, OFDM/CCK levels, error rates, threshold crossings, counter restarts, MIB counter enable/disable writes, and stable link behavior under low-noise and high-noise RF conditions.
