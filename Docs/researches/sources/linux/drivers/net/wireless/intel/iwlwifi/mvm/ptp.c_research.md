# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/ptp.c

## Purpose
This file implements MVM PTP hardware-clock support using the firmware or device GP2 time source. It registers a PHC clock, converts GP2 microsecond timestamps into adjusted nanoseconds, handles GP2 wraparound, supports clock adjustment operations, and provides cross timestamps against system realtime.

## Important APIs/Data Structures
Public entry points are `iwl_mvm_ptp_init`, `iwl_mvm_ptp_remove`, and `iwl_mvm_ptp_get_adj_time`. PTP callbacks include `iwl_mvm_phc_get_crosstimestamp`, `iwl_mvm_ptp_gettime`, `iwl_mvm_ptp_settime`, `iwl_mvm_ptp_adjtime`, and `iwl_mvm_ptp_adjfine`.

The central state is `struct ptp_data` embedded in `struct iwl_mvm`. It stores the registered `ptp_clock`, `ptp_clock_info`, wrap-monitor delayed work, last GP2 reading, wrap counter, scale-update GP2, adjusted time at last scale update, scaled frequency, and delta. Constants define 32-bit GP2 wrap size, periodic wrap check time, scaled PPM conversion, old-read threshold, and cross-timestamp sampling count.

## Control Flow
`iwl_mvm_ptp_init` fills `ptp_clock_info`, assigns callbacks, initializes scaled frequency to the nominal scale factor, initializes delayed work, and registers the PHC. `iwl_mvm_ptp_remove` unregisters the clock, clears clock info and last GP2, and cancels wrap work.

Every time a GP2 value is read, `iwl_mvm_ptp_update_new_read` compares it with the previous value. Small backward movement is treated as an old read and ignored; larger backward movement increments the wrap counter. It then stores the new GP2 and schedules delayed wrap monitoring.

`iwl_mvm_ptp_get_adj_time` expands GP2 time across wraps, rejects timestamps older than the last frequency-scale update, scales the elapsed time by `scaled_freq`, and adds the saved adjusted base time and delta. `adjtime` changes delta. `adjfine` snapshots current adjusted time, resets wrap and delta tracking, and updates scaled frequency from the passed scaled PPM value.

Cross timestamping either asks firmware for synchronized GP2/platform time when the synchronized-time capability exists or loops over software reads and keeps the sample with the smallest system-time-to-GP2 delta. The resulting GP2 timestamp is converted through `iwl_mvm_ptp_get_adj_time`.

## Dependencies
The file depends on Linux PTP clock APIs, timekeeping types, 64-bit math helpers, MVM firmware command sending, synchronized time firmware API, `iwl_mvm_get_systime`, `iwl_mvm_get_sync_time`, firmware capability checks, workqueues, and `mvm->mutex`.

## Integration Points
`ops.c` removes PTP during op-mode stop, and startup paths call `iwl_mvm_ptp_init` when the device supports it. RX timestamp reporting can use `iwl_mvm_ptp_get_adj_time` through the declaration in `mvm.h`. Firmware synchronized-time support integrates through `WNM_PLATFORM_PTM_REQUEST_CMD` in the data path group.

## Risks
GP2 is a wrapping 32-bit microsecond counter, so missed wrap checks or stale reads can skew time by a large amount. The old-read threshold is heuristic and assumes small backward differences are stale, not wraps. `iwl_mvm_get_crosstimestamp_fw` validates response length but returns without freeing the response packet on the success path in this file, which is a lifetime detail worth auditing. `settime64` is unsupported, so users can only adjust by delta/frequency. All PTP operations that touch hardware must hold `mvm->mutex` to serialize firmware/device reads.

## Test/Build Signals
Build requires PTP clock kernel support. Runtime tests should verify PHC registration and unregister, `gettime64`, `getcrosststamp` with and without firmware synchronized-time capability, `adjtime`, `adjfine`, wraparound handling, old-read suppression, delayed wrap work cancellation, and behavior when PTP registration returns an error or NULL.
