# Research: sources/linux/drivers/ptp/ptp_s390.c

## Purpose

This file registers s390 PTP clock devices backed by the s390 STCKE clock and physical clock query. The clocks are read-only and expose system/device cross-timestamp support for the STCKE clock when STP is enabled.

## Important APIs/Data Structures

- `ptp_stcke_clock` and `ptp_qpt_clock` hold the two registered PTP clock devices.
- `ptp_s390_stcke_info` defines the `s390 STCKE Clock` with gettime, settime unsupported, adjustment unsupported, and cross-timestamp support.
- `ptp_s390_qpt_info` defines the `s390 Physical Clock` with gettime only.
- `eitod_to_timespec64()` and `tod_to_timespec64()` convert TOD clock values relative to `TOD_UNIX_EPOCH`.
- `s390_arch_ptp_get_crosststamp()` fills device time and `CSID_S390_TOD` counter values for `get_device_system_crosststamp()`.

## Control Flow

- Module init registers the STCKE PTP clock first, then registers the QPT physical clock. If the second registration fails, the first is unregistered.
- STCKE gettime checks `stp_enabled()`, reads the extended TOD clock with `store_tod_clock_ext()`, converts to `timespec64`, and returns it.
- QPT gettime invokes `ptff(..., PTFF_QPT)` and converts the returned TOD value.
- STCKE cross-timestamp checks `stp_enabled()` and delegates to `get_device_system_crosststamp()` using the local s390 callback.
- Module exit unregisters both clocks in reverse order.

## Dependencies

- s390 TOD/STP architecture helpers from `asm/stp.h`.
- PTP core internals through `ptp_private.h`.
- Generic cross-timestamp infrastructure and clocksource ID `CSID_S390_TOD`.
- Kernel time conversion helpers for TOD-to-nanosecond conversion.

## Integration Points

- Userspace sees two PTP devices: one for STCKE and one for physical clock query.
- STCKE availability depends on STP being enabled; without STP, STCKE gettime and cross-timestamp return unsupported.
- Cross-timestamp consumers can correlate the STCKE device time with the s390 TOD system counter.

## Risks

- Both clocks are non-adjustable; userspace synchronization tools must not assume adjtime/adjfine/settime are supported.
- STCKE reads fail when STP is disabled, but QPT reads do not perform that check.
- Conversion subtracts `TOD_UNIX_EPOCH`; incorrect TOD epoch constants or architecture semantics would affect all reported times.
- The module registers two devices; partial init failure must keep unregister order correct.

## Test/Build Signals

- Build signal: only s390 builds with TOD/STP helpers and PTP core support should compile this file.
- Init signal: module load should create `s390 STCKE Clock` and `s390 Physical Clock` PTP devices.
- Runtime signal: STCKE gettime/cross-timestamp should succeed when `stp_enabled()` is true and return `-EOPNOTSUPP` otherwise.
- Operation signal: adjfine, adjtime, and settime should consistently return unsupported.
