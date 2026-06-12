# Research: sources/linux/drivers/net/wireless/ath/hw.c

## Purpose
`hw.c` contains shared Atheros hardware helper routines for BSSID mask programming and cycle counter accounting.

## Important APIs and Data Structures
Exported APIs are `ath_hw_setbssidmask()`, `ath_hw_cycle_counters_update()`, and `ath_hw_get_listen_time()`. They operate on `struct ath_common`, its register ops, MAC address, BSSID mask, cycle counter structures `cc_ani` and `cc_survey`, and clock rate.

## Control Flow
`ath_hw_setbssidmask()` writes the device MAC and BSSID mask registers using unaligned little-endian extraction. `ath_hw_cycle_counters_update()` freezes hardware counters, reads cycle/busy/RX/TX values, clears them, unfreezes, and accumulates both ANI and survey counters. `ath_hw_get_listen_time()` computes listen time from ANI counters and resets that accumulator.

## Dependencies
The file depends on `ath.h`, `reg.h`, Linux export support, and unaligned access helpers. It requires `common->ops->read` and `common->ops->write` to be valid register accessors.

## Integration Points
Ath-family drivers call these helpers from hardware configuration, virtual-interface/BSSID updates, ANI logic, and survey reporting. Register addresses and masks come from `reg.h`.

## Risks
Cycle counter updates must be called with `common->cc_lock` held as documented; otherwise concurrent reads/reset can corrupt accounting. Listen-time calculation divides by `common->clockrate * 1000`, so clockrate must be initialized and nonzero. BSSID mask programming is intentionally broad and may ACK frames not truly destined for the device in multi-BSS modes.

## Test and Build Signals
Build signal is successful export against ath drivers using `ath_common`. Runtime validation includes correct register writes during MAC/BSSID changes, monotonic survey counters, sane listen-time values, and no divide-by-zero or lockdep complaints.
