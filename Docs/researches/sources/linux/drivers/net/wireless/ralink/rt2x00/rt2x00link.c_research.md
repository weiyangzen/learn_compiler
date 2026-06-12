# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00link.c

## Purpose
`rt2x00link.c` implements generic link-quality tracking, periodic link tuning, optional software antenna diversity, LED quality updates, gain/VCO calibration scheduling, and watchdog scheduling for rt2x00 devices.

## Important APIs/Data Structures
Public functions include `rt2x00link_update_stats()`, `rt2x00link_start_tuner()`, `rt2x00link_stop_tuner()`, `rt2x00link_reset_tuner()`, `rt2x00link_start_watchdog()`, `rt2x00link_stop_watchdog()`, and `rt2x00link_register()`. Internally it uses `struct link`, `struct link_qual`, `struct link_ant`, EWMA RSSI helpers, and antenna diversity flags.

## Control Flow
RX beacon statistics update global and antenna RSSI EWMAs only for associated station interfaces and beacons from the current BSS. Starting the tuner resets quality state and schedules delayed work if a STA/AP interface exists and scanning is not active. Each tuner run exits if radio is off or scanning, locks configuration, gathers driver link stats, computes RSSI fallback, calls hardware `link_tuner` if supported, updates quality LED, evaluates or samples antenna diversity, performs periodic gain and VCO calibration, increments the count, and reschedules itself. Watchdog work calls the driver watchdog callback at its configured interval while the radio remains enabled.

## Dependencies
The file depends on delayed work, mac80211 frame helpers, rt2x00 capability flags, driver callbacks for link stats/tuner/calibration/watchdog, LED quality updates, and configuration antenna helper.

## Integration Points
Radio enable starts tuner/watchdog through `rt2x00dev.c`; radio disable and remove stop them. RX done calls `rt2x00link_update_stats()`. Hardware drivers implement optional tuning/calibration/watchdog callbacks through `rt2x00lib_ops`.

## Risks
Tuner work races with configuration changes, so it uses `conf_mutex`; callers must follow the same locking expectations. Antenna diversity invokes `rt2x00lib_config_antenna()`, which can stop/restart RX and reset quality stats. RSSI fallback to `-128` intentionally drives maximum sensitivity but can over-tune if stats are not collected. Watchdog work is expected to run in a context where it can schedule recovery work safely.

## Test/Build Signals
Runtime signals include tuner work starting only for active STA/AP roles, stopping during scan or radio-off, RSSI and LED quality updates from beacons, antenna diversity switching under RSSI changes, periodic AGC/VCO callbacks at expected counts, and watchdog rescheduling only while the device is present and enabled.
