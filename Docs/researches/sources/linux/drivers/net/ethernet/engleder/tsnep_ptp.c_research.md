# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_ptp.c

## Purpose
`tsnep_ptp.c` implements PTP hardware clock and hardware timestamp configuration support for the TSNEP MAC. It provides PHC registration, time read/set/adjust callbacks, cycle counter reads, and netdev hwtstamp get/set handlers.

## Important APIs/Data Structures
- `tsnep_get_system_time()` reads the 64-bit hardware system time using high-low-high sampling to avoid rollover races.
- `tsnep_ptp_hwtstamp_get()` and `tsnep_ptp_hwtstamp_set()` expose `kernel_hwtstamp_config` through netdev operations.
- `tsnep_ptp_adjfine()`, `tsnep_ptp_adjtime()`, `tsnep_ptp_gettimex64()`, `tsnep_ptp_settime64()`, and `tsnep_ptp_getcyclesx64()` populate `struct ptp_clock_info`.
- `adapter->ptp_lock` serializes writes to the split system-time registers.
- `adapter->hwtstamp_config` records the currently accepted TX and RX timestamp modes.

## Control Flow
Initialization clears timestamp filters, fills `ptp_clock_info`, initializes the spinlock, and registers the PHC. Timestamp configuration accepts TX off/on and collapses many RX PTP/NTP filters to `HWTSTAMP_FILTER_ALL`; unsupported modes return `-ERANGE`. Time reads sample split registers until the high word is stable. Time set/adjust operations write the high word first and low word second because hardware latches the update on the low write. Cleanup unregisters the PHC if it was registered.

## Dependencies
- TSNEP register definitions for system time, counter, and clock-rate registers.
- Linux PTP clock infrastructure, timestamping API, `timespec64` conversions, and netdev private data.
- `tsnep_main.c` consumes hwtstamp configuration for TX descriptor timestamp requests and RX inline timestamp interpretation.

## Integration Points
- Called from probe/remove via `tsnep_ptp_init()` and `tsnep_ptp_cleanup()`.
- Connected to netdev through `ndo_hwtstamp_get` and `ndo_hwtstamp_set`.
- `tsnep_tc.c` and `tsnep_selftests.c` use `tsnep_get_system_time()` for gate-control scheduling and validation.
- TX/RX paths in `tsnep_main.c` consult `adapter->hwtstamp_config`.

## Risks
- Split 64-bit register access is sensitive to rollover; all readers must keep the high-low-high pattern.
- Frequency adjustment uses fixed assumptions about 8 ns clock cycles and hardware fractional bits.
- RX filter configuration accepts broad filter classes but normalizes them to all packets, which may surprise users expecting narrow hardware filters.
- Register writes are protected by a spinlock, but concurrent readers are lockless by design.

## Test/Build Signals
- Successful probe should log PHC registration when the clock is added.
- Useful runtime checks include `ethtool -T`, `phc_ctl`, `phc2sys`, `testptp`, TX timestamp requests, RX timestamp filters, and adjustfine/adjtime operations.
- Build coverage must include TSNEP with PTP clock support available in the kernel configuration.
