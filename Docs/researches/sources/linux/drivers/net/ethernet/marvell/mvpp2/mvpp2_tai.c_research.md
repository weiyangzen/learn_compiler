# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_tai.c

## Purpose

This file implements PP2.2 TAI/PTP clock support for MVPP2. It registers a kernel PTP clock, programs the TAI TOD step, supports fine frequency adjustment, time adjustment, get/set time operations, and converts compact RX/TX hardware timestamps into full `ktime` values.

## Important APIs and Data Structures

- `struct mvpp2_tai` owns `struct ptp_clock_info`, the registered `ptp_clock`, MMIO base, spinlock, fixed-point period, and a cached full timestamp.
- `mvpp22_tai_probe()` allocates and initializes TAI state, registers the PTP clock, and stores it in `priv->tai`.
- `mvpp22_tai_ptp_clock_index()` returns the PTP clock index.
- `mvpp22_tai_tstamp()` expands a 32-bit hardware timestamp, with two seconds bits and thirty nanoseconds bits, into `skb_shared_hwtstamps`.
- `mvpp22_tai_start()` and `mvpp22_tai_stop()` manage periodic auxiliary work that refreshes the cached timestamp.
- PTP callbacks include `mvpp22_tai_adjfine()`, `mvpp22_tai_adjtime()`, `mvpp22_tai_gettimex64()`, and `mvpp22_tai_settime64()`.

## Control Flow

Probe sets the TAI period to exactly `3 << 32` fixed-point nanoseconds, writes the TOD step registers, releases reset, fills PTP capabilities, registers a cleanup action, and registers the PTP clock. Get-time triggers a hardware capture operation while collecting system pre/post timestamps, then reads one of the valid capture registers. Set-time writes TLV registers and triggers an update operation. Fine adjustment calculates a signed fractional-period delta and triggers a frequency update. Auxiliary work reads the TAI time every two seconds so `mvpp22_tai_tstamp()` can reconstruct full seconds for queue timestamps.

## Dependencies

The file depends on Linux MMIO, PTP clock, slab allocation, `timespec64`, and SKB hardware timestamp APIs. It depends on `mvpp2.h` for TAI register offsets, `struct mvpp2`, and storage of the TAI pointer.

## Integration Points

MVPP2 probe calls `mvpp22_tai_probe()` for PP2.2 hardware. Packet timestamping paths call `mvpp22_tai_tstamp()` after hardware emits compact timestamps. Interface open/close or timestamp enable paths can call `mvpp22_tai_start()` and `mvpp22_tai_stop()` to keep the timestamp cache fresh.

## Risks

The file documents a hardware limitation: external use of `PTP_EVENT_REQ` is unsafe because trigger input is unmaskable and can execute the currently selected TCF operation. All TAI register operations are serialized with `tai->lock`; missing serialization could mix capture, update, increment, decrement, or frequency-update commands. The timestamp expansion assumes the cached full timestamp is refreshed often enough that the two hardware seconds bits disambiguate correctly. The fine-adjust math rejects out-of-range signed 32-bit fractional values but still depends on fixed 3 ns hardware period assumptions.

## Test and Build Signals

Build signals include successful compilation with PTP clock support. Runtime signals include successful PTP clock registration, `ptp4l`/`phc2sys` visibility of the clock, successful `gettimex64` captures, expected behavior for time set/adjust operations, and monotonic/full packet timestamps around seconds wrap boundaries. A busy capture or unsafe external trigger use would surface as `-EBUSY` reads or unexpected clock jumps.
