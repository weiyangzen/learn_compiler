# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-ptp.c

## Purpose
This file registers and implements the XGBE PTP hardware clock interface. It provides PHC frequency adjustment, time adjustment, time read/write, and periodic output enable operations backed by MAC timestamp registers and PPS programming.

## Important APIs and Data Structures
- `struct ptp_clock_info` is stored in `pdata->ptp_clock_info` and filled by `xgbe_ptp_register()`.
- `xgbe_adjfine()`, `xgbe_adjtime()`, `xgbe_gettimex()`, `xgbe_settime()`, and `xgbe_enable()` are the PHC operations.
- `pdata->ptp_clock` stores the registered PHC handle.
- `pdata->tstamp_lock` serializes timestamp register access.

## Control Flow
Registration names the PHC after the netdev, sets `max_adj` to the PTP clock rate, installs PHC callbacks, publishes periodic-output and external timestamp counts from hardware features, calls `ptp_clock_register()`, stores the resulting clock, disables MAC timestamping initially, and resets the stored hwtstamp config to off.

Clock adjustment operations compute a new addend or signed time delta and call hwtstamp helper functions under the timestamp spinlock. `xgbe_gettimex()` brackets the hardware time read with `ptp_read_system_prets()` and `ptp_read_system_postts()` for cross timestamping. `xgbe_enable()` only supports `PTP_CLK_REQ_PEROUT`; it copies request timing into `pdata->pps[index]` and calls `xgbe_pps_config()`.

## Dependencies
The file depends on Linux PTP clock, net timestamp, clocksource, and spinlock APIs. It depends on `xgbe-hwtstamp.c` for timestamp register helpers and on `xgbe-pps.c` for per-output generation.

## Integration Points
- `xgbe-main.c` calls `xgbe_ptp_register()` after netdev registration and `xgbe_ptp_unregister()` during deconfiguration.
- `xgbe-ethtool.c` reports the PHC index and timestamp capabilities.
- Packet timestamp paths in `xgbe-hwtstamp.c` share the same timestamp lock and MAC timestamp state.

## Risks
All PHC register access is spinlock-protected, so helper functions called here must remain atomic-safe enough for that context. `xgbe_enable()` trusts the PTP core to provide a valid perout index within `n_per_out`. Negative time adjustment logic must match MAC timestamp representation for nanosecond versus binary rollover modes. Registration failure is logged but does not fail netdev registration, so timestamp features may be absent on otherwise working devices.

## Test and Build Signals
Build signals include `CONFIG_PTP_1588_CLOCK` reachable builds and current `ptp_clock_info` callback names. Runtime validation includes PHC registration under `/dev/ptp*`, `ethtool -T` PHC index reporting, `testptp` get/set/adjfine/adjtime/perout operations, and clean PHC unregister during driver remove.
