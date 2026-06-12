# Research: sources/linux/drivers/net/dsa/hirschmann/hellcreek_ptp.c

## Purpose
`hellcreek_ptp.c` implements the Hellcreek PTP hardware clock support and related LED status outputs. It provides PTP register accessors, PHC get/set/adjust operations, software tracking of seconds around limited hardware timestamp width, periodic overflow maintenance, LED class-device registration for `sync_good` and `is_gm`, and cleanup.

## Important APIs and data structures
- `hellcreek_ptp_read()` and `hellcreek_ptp_write()` access the PTP MMIO window.
- `hellcreek_ptp_setup()` initializes `struct ptp_clock_info`, registers the PHC, enables offset/drift correction, registers LEDs, and starts overflow work.
- `hellcreek_ptp_free()` unregisters LEDs, cancels overflow work, and unregisters the PHC.
- `hellcreek_ptp_gettime_seconds()` is used by timestamping code to reconstruct full packet timestamps.
- PTP clock callbacks include gettimex64, settime64, adjfine, adjtime, enable, and auxiliary work through `hellcreek_hwtstamp_work()`.

## Control flow
Clock reads trigger a hardware snapshot, read the synchronized snapshot data registers, collect system pre/post timestamps around the low nanoseconds read, and return nanoseconds. Since hardware exposes only limited seconds state, `__hellcreek_ptp_gettime()` increments `hellcreek->seconds` when nanoseconds wrap below `last_ts` and returns a software-composed nanosecond value. Periodic delayed work calls this path four times per second to avoid missed overflow.

Settime writes five 16-bit words into the hardware clock write register and updates software seconds/last timestamp under `ptp_lock`. Adjfine calculates a drift addend from scaled ppm and writes the drift register. Adjtime either performs a direct set for large deltas or programs slow offset correction registers for smaller adjustments. LED setup reads child `leds` nodes, applies labels/default states, wires brightness callbacks to `STATUS_OUT`, and registers both LED class devices.

## Dependencies
The file depends on PTP clock kernel APIs, OF LED-node parsing, LED classdev support, delayed work, time conversion helpers, and local Hellcreek PTP/hwtstamp headers.

## Integration points
- Called by `hellcreek_probe()` after DSA registration and before hwtstamp setup.
- Hwtstamp code calls `hellcreek_ptp_read()`, `hellcreek_ptp_write()`, and `hellcreek_ptp_gettime_seconds()`.
- Taprio scheduling in `hellcreek.c` reads `hellcreek->seconds` and `last_ts` under `ptp_lock` to decide when to arm schedules.
- Device tree must provide two LED child nodes under `leds` for successful setup in this implementation.

## Risks
- PTP setup fails if LED nodes are absent or incomplete, making LEDs effectively mandatory for PHC registration success.
- Seconds tracking depends on overflow work running often enough and all time reads taking `ptp_lock`; missed wraps would corrupt full timestamps.
- `hellcreek_ptp_gettime_seconds()` subtracts one second when `last_ts <= ns`; callers must pass timestamps from the same nanosecond epoch semantics.
- Adjfine and adjtime calculations are hardware-specific and can silently misadjust the clock if constants are wrong.
- LED cleanup assumes both LEDs were registered when `hellcreek_ptp_free()` runs; setup error paths partially handle this but need coverage.

## Test/build signals
Build requires PTP clock and LED class support. Runtime signals include a registered PHC with a stable name, working `phc2sys`/`testptp` get/set/adj operations, overflow work maintaining monotonic seconds across nanosecond wrap, hwtstamp worker scheduling through the PHC, LED brightness get/set updating `STATUS_OUT`, and clean unregister paths on probe failure and remove.
