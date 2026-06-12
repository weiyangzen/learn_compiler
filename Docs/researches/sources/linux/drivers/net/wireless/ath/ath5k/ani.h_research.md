# Research: sources/linux/drivers/net/wireless/ath/ath5k/ani.h

## Purpose
`ani.h` declares the ath5k Adaptive Noise Immunity interface, thresholds, modes, state structure, and manual control functions used by `ani.c` and other ath5k code.

## Important APIs/Data Structures
- Threshold macros define the listen period, high/low OFDM and CCK trigger rates, RSSI thresholds, and maximum firstep/noise-immunity levels.
- `enum ath5k_ani_mode` selects off, manual low sensitivity, manual high immunity, or automatic ANI operation.
- `struct ath5k_ani_state` stores current ANI mode, tuning levels, weak-signal flags, max spur level, current-period error/listen counters, last-period stats, cycle-counter snapshots, and cumulative error stats.
- Public operations include `ath5k_ani_init()`, `ath5k_ani_mib_intr()`, `ath5k_ani_calibration()`, and `ath5k_ani_phy_error_report()`.
- Manual control declarations expose each register-tuning knob independently.

## Control Flow
The header has no runtime flow. It defines the state machine inputs and public entry points used by initialization, interrupts, calibration timers/tasklets, older-hardware RX error reporting, and optional debug paths.

## Dependencies
- Includes `../ath.h` for shared ath structures such as cycle counters.
- Forward-declares `enum ath5k_phy_error_code` and depends on `struct ath5k_hw` being visible to callers.
- Its constants must match the algorithm and hardware register programming in `ani.c`.

## Integration Points
- `struct ath5k_ani_state` is embedded in `struct ath5k_hw`.
- Interrupt, RX, calibration, debug, and manual-control code use these declarations to coordinate ANI behavior.
- Debug builds expose `ath5k_ani_print_counters()`.

## Risks
- Changing thresholds or maximum levels directly alters RF behavior across all ath5k devices.
- State fields are updated from interrupt/tasklet/calibration contexts, so callers must respect the synchronization model established by `ani.c`.
- Comments and exported declarations are the main contract; mismatches between this header and `ani.c` can cause build failures or misleading debug output.

## Test/Build Signals
- Build ath5k with normal and debug configurations to validate all declarations.
- Runtime validation should observe sane state transitions in `ath5k_ani_state` under different PHY error rates and RSSI ranges.
- Older hardware paths should exercise `ath5k_ani_phy_error_report()` while newer hardware should exercise MIB/counter-driven ANI.
