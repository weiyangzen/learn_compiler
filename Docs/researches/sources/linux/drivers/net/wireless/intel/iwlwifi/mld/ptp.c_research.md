# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/ptp.c

## Purpose

This file registers and implements a PTP hardware clock for the MLD driver using the device GP2 timer. It converts GP2 microsecond timestamps into adjusted nanoseconds, supports frequency and time adjustment through PHC callbacks, tracks GP2 wraparound, and retrieves firmware/platform cross-timestamps.

## Important APIs/Data Structures

- `iwl_mld_ptp_init()` initializes `struct ptp_data`, fills `ptp_clock_info`, and registers the PHC.
- `iwl_mld_ptp_remove()` unregisters the PHC and cancels delayed wrap tracking.
- `iwl_mld_ptp_get_adj_time()` converts a base GP2 timestamp in ns to adjusted PHC time using wrap count, delta, and scaled frequency.
- PHC callbacks include gettime, unsupported settime, adjtime, adjfine, and getcrosststamp.
- `PTP_SCALE_FACTOR`, `IWL_PTP_GP2_WRAP`, `IWL_PTP_WRAP_TIME`, and `IWL_PTP_WRAP_THRESHOLD_USEC` define frequency scale and wrap behavior.

## Control Flow

Gettime reads GP2 from the device PRPH register, locks PTP data, updates wrap tracking, computes adjusted time, and returns a `timespec64`. Adjtime adds a nanosecond delta under lock. Adjfine snapshots the current adjusted time with the old frequency, resets delta/wrap state, stores the GP2 point of the update, and installs the new scaled frequency.

A delayed work item periodically reads GP2 so wraparound can be observed even when no PTP calls occur. Cross timestamp flow sends `WNM_PLATFORM_PTM_REQUEST_CMD` under wiphy lock, validates the response size, converts firmware GP2 10 ns units to usec, and fills `system_device_crosststamp`.

## Dependencies

The file depends on Linux PTP clock kernel APIs, delayed work, timekeeping helpers, spinlocks, firmware synced-time command structures, `iwl_read_prph()`, transport MAC config GP2 register address, and `iwl_mld_send_cmd()`.

## Integration Points

`rx.c` can call `iwl_mld_ptp_get_adj_time()` in monitor mode to expose adjusted radiotap timestamps. Driver probe/remove paths call PTP init/remove. Firmware command handling provides platform cross timestamp support.

## Risks

GP2 reads can return the sentinel `0x5a5a5a5a`, which is treated as invalid. Wrap detection distinguishes old reads from wraparound using a 5000 usec threshold; unusual delayed or out-of-order reads could affect `wrap_counter`. `iwl_mld_ptp_get_adj_time()` requires the PTP spinlock, and callers must honor that. Cross timestamp sends a firmware command while taking and releasing the wiphy lock internally.

## Test/Build Signals

Build requires PTP clock support and firmware synced-time definitions. Runtime logs show PHC registration/unregistration, GP2 wrap detection, adjusted-time calculations, adjfine changes, and cross timestamp failures. Tests should exercise wraparound math, adjtime/adjfine interactions, invalid GP2 reads, and firmware response-size validation.
