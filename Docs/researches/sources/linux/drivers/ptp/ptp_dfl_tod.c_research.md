# Research: sources/linux/drivers/ptp/ptp_dfl_tod.c

## Purpose
`ptp_dfl_tod.c` exposes an Intel FPGA DFL Time-of-Day private feature as a Linux PTP Hardware Clock. It maps the DFL feature register block and implements PHC time read/set plus fine and coarse adjustment.

## Important APIs/Data Structures
- Register definitions cover the DFL feature ID, clock frequency, seconds/nanoseconds registers, period, adjustment period/count, drift adjustment, and drift rate.
- `struct dfl_tod` embeds `ptp_clock_info`, device pointer, registered `ptp_clock`, MMIO base, and spinlock protecting ToD registers.
- PHC callbacks are `dfl_tod_adjust_fine()`, `dfl_tod_adjust_time()`, `dfl_tod_get_timex()`, and `dfl_tod_set_time()`.
- Driver entry points are `dfl_tod_probe()` and `dfl_tod_remove()` with a `dfl_driver` matching `FME_FEATURE_ID_TOD`.

## Control Flow
Fine frequency adjustment reads the hardware clock rate, converts scaled ppm to ppb, calculates the base period and drift compensation using `gcd()`, bounds values to register masks, and writes period/drift registers under lock. Time adjustment decides whether a delta can be applied by temporary period changes (`fine_adjust_tod_clock()`) or needs direct coarse time rewrite (`coarse_adjust_tod_clock()`). Reads take system pre/post timestamps around the register snapshot sequence. Set-time writes seconds high, seconds low, and nanoseconds in the hardware-required reverse order. Probe allocates state, maps DFL MMIO, initializes the PHC ops, registers the PHC, and stores driver data; remove unregisters it.

## Dependencies
The driver depends on FPGA DFL bus APIs, MMIO accessors, PTP clock kernel API, spinlocks, bitfield helpers, `readl_poll_timeout_atomic()`, `gcd()`, and Linux unit constants.

## Integration Points
`PTP_DFL_TOD` in Kconfig selects this driver when `FPGA_DFL` and PTP core are enabled. Userspace sees the FPGA ToD as `/dev/ptpN`; synchronization tools can use `gettimex64` quality samples from the pre/post timestamp path.

## Risks
Adjustment arithmetic can divide by zero if the current period leaves no adjustment headroom for a requested sign. Large deltas fall back to coarse rewrites that may step time abruptly. The hardware snapshot/write ordering is significant; changing order can produce inconsistent timestamps. All register access is spinlock-protected, so polling waits must remain atomic-safe.

## Test/Build Signals
Signals include successful DFL feature match, MMIO mapping, PHC registration, valid `clock_gettime` values, set-time round trips, adjfine within `TOD_MAX_ADJ`, positive/negative adjtime behavior, and clean unregister on DFL device removal.
