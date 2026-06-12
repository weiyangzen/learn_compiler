# Research: sources/linux/drivers/net/dsa/hirschmann/hellcreek_ptp.h

## Purpose
`hellcreek_ptp.h` declares the Hellcreek PTP-clock interface and PTP register definitions shared by the PTP, hwtstamp, and main switch driver files. It also defines adjustment limits, overflow-check cadence, status-output LED bits, and container helper macros.

## Important APIs and data structures
- Adjustment constants include `MAX_NS_PER_STEP`, `MIN_CLK_CYCLES_BETWEEN_STEPS`, `MAX_SLOW_OFFSET_ADJ`, and `HELLCREEK_OVERFLOW_PERIOD`.
- Register definitions cover PTP settings, command/snapshot, clock status, clock read/write/offset/drift, snapshot data sources, and `STATUS_OUT`.
- Public prototypes are `hellcreek_ptp_setup()`, `hellcreek_ptp_free()`, `hellcreek_ptp_read()`, `hellcreek_ptp_write()`, and `hellcreek_ptp_gettime_seconds()`.
- Helper macros convert from `ptp_clock_info`, overflow delayed work, or LED classdev to `struct hellcreek`.

## Control flow
The header has no direct control flow. Its constants are used by the PTP clock callbacks to snapshot time, write time, adjust drift/offset, and periodically maintain software seconds. The LED status bits are used by brightness callbacks to update the PTP status output register.

## Dependencies
The header depends on bit operations, PTP clock kernel types, and shared Hellcreek structures from `hellcreek.h`.

## Integration points
- Included by `hellcreek.c`, `hellcreek_ptp.c`, and `hellcreek_hwtstamp.c`.
- `ptp_to_hellcreek()` is used by PTP callbacks and hwtstamp auxiliary work.
- `hellcreek_ptp_gettime_seconds()` is the bridge from raw packet timestamp nanoseconds to full PHC time.
- Status output constants integrate PHC state LEDs with the LED class subsystem.

## Risks
- `MAX_SLOW_OFFSET_ADJ` uses `(1 << 30)` before casting to unsigned long long; this is currently within signed int range but should be treated carefully if widened.
- Overflow period assumes the hardware nanosecond counter and scheduler latency will not miss wrap events.
- Container macros require the embedded members in `struct hellcreek` to remain named and typed exactly as expected.

## Test/build signals
Build validation comes from compiling Hellcreek PTP and hwtstamp objects with PTP enabled. Runtime signals include correct PHC registration, successful get/set/adjust operations, overflow delayed work execution, and LED status output changes through the declared register bits.
