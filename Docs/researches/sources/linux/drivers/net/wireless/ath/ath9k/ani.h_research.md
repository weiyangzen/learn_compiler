# Research: sources/linux/drivers/net/wireless/ath/ath9k/ani.h

## Purpose

This header defines ath9k Adaptive Noise Immunity constants, command identifiers, state structures, statistics structures, and exported function prototypes used by the ath9k hardware layer.

## Important APIs/Data Structures

- Trigger constants such as `ATH9K_ANI_OFDM_TRIG_HIGH`, `ATH9K_ANI_OFDM_TRIG_LOW`, `ATH9K_ANI_CCK_TRIG_HIGH`, and `ATH9K_ANI_CCK_TRIG_LOW` define PHY error-rate thresholds in errors per second.
- RSSI thresholds `ATH9K_ANI_RSSI_THR_HIGH` and `ATH9K_ANI_RSSI_THR_LOW` guide weak-signal and low-RSSI behavior.
- `ATH9K_ANI_PERIOD` and `ATH9K_ANI_POLLINTERVAL` define ANI evaluation and polling timing.
- `enum ath9k_ani_cmd` names hardware adjustment commands for OFDM weak signal detection, FIR step level, spur immunity level, MRC CCK, and all settings.
- `struct ath9k_mib_stats` accumulates RTS, ACK, FCS, and beacon counter data.
- `struct ath9k_ani_default` stores INI default register values for ANI-related thresholds.
- `struct ar5416AniState` stores current immunity levels, turn state, feature toggles, listen time, PHY error counters, and saved INI defaults.
- `struct ar5416Stats` stores ANI adjustment/error/reset statistics, average beacon RSSI, and MIB stats.

## Control Flow

The header does not execute code directly. It supplies the state and constants consumed by `ani.c` and hardware-specific ANI control code. Monitor and reset flows read and update `struct ar5416AniState`, compare counters against the trigger constants, issue commands from `enum ath9k_ani_cmd`, and update `struct ar5416Stats`.

## Dependencies

This header depends on ath9k hardware types such as `struct ath_hw`, which are declared by including hardware headers around it. It also uses kernel integer types and booleans. The `BEACON_RSSI(ahp)` macro assumes `ahp->stats.avgbrssi` exists in the ath9k hardware state.

## Integration Points

`ani.h` is included by ath9k hardware code to share ANI state layout and exported prototypes. `ah_mibStats` maps to `stats.ast_mibstats`, letting hardware code use a shorter alias. The prototypes `ath9k_enable_mib_counters()`, `ath9k_hw_disable_mib_counters()`, and `ath9k_hw_ani_init()` are implemented in `ani.c`; `ath9k_hw_ani_monitor()` is declared elsewhere but uses the same structures and constants.

## Risks

- Threshold constants are tuned values; changing them affects RF behavior and can regress throughput, sensitivity, or false-positive noise adaptation.
- `struct ar5416AniState` stores several related levels independently. Inconsistent updates can leave hardware registers and software state out of sync.
- `noiseImmunityLevel` is present alongside OFDM and CCK specific levels, so code must use the intended field for modern ANI logic.
- The `ah_mibStats` macro hides a nested field access and can make refactors of `struct ar5416Stats` risky.

## Test/Build Signals

Compile signals include type compatibility with `ani.c` and hardware code, no duplicate enum conflicts, and successful access to `ah->stats.avgbrssi` and `ah->stats.ast_mibstats`. Runtime signals come from `ani.c`: correct threshold comparisons, MIB counter accumulation, exported init/enable/disable paths, and expected ANI stats movement under changing RF noise.
