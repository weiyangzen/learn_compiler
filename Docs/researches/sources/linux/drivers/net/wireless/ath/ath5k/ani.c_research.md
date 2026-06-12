# Research: sources/linux/drivers/net/wireless/ath/ath5k/ani.c

## Purpose
`ani.c` implements ath5k Adaptive Noise Immunity. It adjusts noise immunity, spur immunity, firstep level, OFDM weak-signal detection, and CCK weak-signal detection based on OFDM/CCK PHY error rates, listen time, RSSI, mode, and hardware counter support.

## Important APIs/Data Structures
- Manual setters `ath5k_ani_set_noise_immunity_level()`, `ath5k_ani_set_spur_immunity_level()`, `ath5k_ani_set_firstep_level()`, `ath5k_ani_set_ofdm_weak_signal_detection()`, and `ath5k_ani_set_cck_weak_signal_detection()` write PHY register fields and update `ah->ani_state`.
- `ath5k_ani_calibration()` is the main periodic algorithm entry point.
- `ath5k_ani_mib_intr()` handles hardware PHY-error counter interrupts and schedules the ANI tasklet when thresholds are exceeded.
- `ath5k_ani_phy_error_report()` supports older hardware that reports PHY errors frame by frame instead of through counters.
- `ath5k_ani_init()` initializes ANI state, mode, register values, and PHY error collection.
- Debug-only `ath5k_ani_print_counters()` prints hardware counters when `CONFIG_ATH5K_DEBUG` is enabled.

## Control Flow
Initialization rejects pre-AR5212 hardware, clears state, selects chip-specific maximum spur level, applies low/high/auto register presets, and enables either hardware PHY error counters or PHY error RX filtering for auto mode. Calibration updates listen time from cycle counters, exits early outside auto mode, harvests PHY errors, scales high/low thresholds by listen time, then raises immunity on high error rates or lowers immunity after several quiet listen periods. Interrupt handling quickly clears/saves PHY counters and schedules the ANI tasklet if accumulated errors exceed thresholds. Older hardware increments counters through `ath5k_ani_phy_error_report()`.

## Dependencies
- Includes `ath5k.h`, `reg.h`, `debug.h`, and `ani.h`.
- Uses ath register helpers such as `AR5K_REG_WRITE_BITS()`, `AR5K_REG_ENABLE_BITS()`, `ath5k_hw_reg_read()`, and `ath5k_hw_reg_write()`.
- Depends on cycle counter helpers from common ath state, beacon RSSI EWMA, hardware capability flags, current channel band, and opmode values such as `NL80211_IFTYPE_AP`.
- Uses the driver tasklet `ah->ani_tasklet` for deferred calibration after interrupts.

## Integration Points
- Calibration timer/tasklet code elsewhere calls `ath5k_ani_calibration()`.
- MIB interrupt handling elsewhere calls `ath5k_ani_mib_intr()`.
- RX paths for older hardware call `ath5k_ani_phy_error_report()` with PHY error codes.
- Debug and sysfs/debugfs paths can expose ANI state and counters.

## Risks
- Register tuning values are hardware-sensitive; incorrect values can reduce sensitivity, increase false detects, or harm throughput.
- Error thresholds are scaled by listen time, so bad cycle-counter accounting can make ANI overreact or fail to react.
- The algorithm has RSSI and IBSS TODOs; shared beacon RSSI may not represent all peers.
- Interrupt context paths intentionally clear counters quickly, so races or missed scheduling can lose error information.
- Bounds checks in manual setters prevent invalid levels but silently leave prior hardware state after logging.

## Test/Build Signals
- Compile with and without `CONFIG_ATH5K_DEBUG` to cover debug-only counter printing.
- Runtime signals include ANI debug logs, changing `ani_state` levels, MIB interrupts from PHY error counters, and stable connectivity under clean and noisy RF conditions.
- Hardware coverage should include devices with and without `cap_has_phyerr_counters`, AP and STA/IBSS modes, and both 2 GHz and non-2 GHz channels.
