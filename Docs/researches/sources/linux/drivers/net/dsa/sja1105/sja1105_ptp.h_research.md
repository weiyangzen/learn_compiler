# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_ptp.h

## Purpose

This header defines the SJA1105 PTP interface used by the DSA driver. It provides time-unit helpers, PTP command/data structures, timestamping and PHC function prototypes when PTP support is enabled, and safe stubs when the feature is disabled.

## Important APIs/Data Structures

- `SJA1105_TICK_NS` defines the fixed hardware tick size of 8 ns.
- Inline helpers convert between nanoseconds, switch ticks, scheduling base times, and SJA1105 delta units.
- `struct sja1105_ptp_cmd` mirrors PTP control command bits such as start/stop PTP_CLK pin, schedule start/stop, reset, corrected-clock timestamping, and set/add clock mode.
- `struct sja1105_ptp_data` stores PTP timers, timestamp SKB queues, `ptp_clock_info`, PHC pointer, command shadow, serialization mutex, external timestamp state, and last `PTPSYNCTS`.
- Function declarations cover PHC registration, hardware timestamp get/set, ethtool timestamp info, low-level PHC get/set/adjust, PTP control commit, RX/TX timestamp handlers, and SJA1110 metadata processing.

## Control Flow

- With `CONFIG_NET_DSA_SJA1105_PTP` enabled, the header exposes the real PTP API consumed by main, SPI chip descriptors, and tagger integration.
- With PTP disabled, the header keeps `struct sja1105_ptp_data` non-empty by retaining the lock and replaces functions with no-op stubs or `NULL` function macros.
- `future_base_time()` computes the first periodic base time at or after `now`, used by periodic output programming.
- Command packing prototypes are supplied for first-generation E/T and later P/Q/R/S/SJA1110 command bit layouts.

## Dependencies

- Includes `<linux/timer.h>` for timer storage in `struct sja1105_ptp_data`.
- Relies on `sja1105.h` or including translation units for DSA, SKB, PTP, hwtstamp, packing, and SPI mode type declarations.
- The enabled declarations are implemented in `sja1105_ptp.c`; chip descriptors in `sja1105_spi.c` refer to the command packers and timestamp callbacks.

## Integration Points

- `sja1105_main.c` uses the stubs or real functions transparently through DSA switch ops and setup/teardown paths.
- `sja1105_spi.c` assigns `ptp_cmd_packing`, `rxtstamp`, and `txtstamp` callbacks from this API into chip info structures.
- TAS and static reload paths use low-level `__sja1105_ptp_gettimex`, `__sja1105_ptp_settime`, and `__sja1105_ptp_adjtime` to coordinate schedules and PHC reset recovery.

## Risks

- The disabled-PTP stubs return success for low-level operations, so callers must not assume PHC functionality exists unless the PHC pointer or DSA timestamp callbacks are present.
- Time conversion helpers use integer division and fixed tick sizes; callers must account for truncation.
- `future_base_time()` assumes a positive cycle time; invalid inputs from callers could produce bad periodic output scheduling.
- Function macros set some callbacks to `NULL` when PTP is disabled, so call sites must tolerate optional callbacks.

## Test/Build Signals

- Build signal: both PTP-enabled and PTP-disabled configurations should compile, with `struct sja1105_ptp_data` remaining usable by `sja1105_private`.
- Runtime signal with PTP enabled: PHC registration, ethtool timestamp info, hwtstamp configuration, and SJA1110 metadata timestamp callbacks should be available.
- Runtime signal with PTP disabled: switch setup should still succeed, but DSA timestamp callbacks and ethtool timestamp info should be absent or no-op.
