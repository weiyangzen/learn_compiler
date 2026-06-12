# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_time.c

## Purpose

This file implements FBNIC PTP hardware clock support and timestamp conversion support. The NIC datapath reports truncated 40-bit timestamps, so this file keeps a cached high-time value and a software offset while exposing standard PTP clock callbacks.

## Important APIs/Data Structures

- `fbnic_ptp_setup()` initializes the hardware clock, fills `fbd->ptp_info`, and registers the PTP clock.
- `fbnic_ptp_destroy()` unregisters the PTP clock.
- `fbnic_time_init()`, `fbnic_time_start()`, and `fbnic_time_stop()` initialize per-netdev timestamp synchronization and manage periodic PTP auxiliary work.
- PTP callbacks include `adjfine`, `adjtime`, `gettimex64`, `settime64`, and `do_aux_work`.
- `fbn->time_high`, `fbn->time_offset`, and `fbn->time_seq` are the shared conversion state used by datapath timestamp conversion in `fbnic_txrx.c`.

## Control Flow

PTP setup resets the NIC PTP counter, programs the addend for the 600 MHz device clock, enables output timestamping, initializes offset/high cache to zero, and registers the clock. When the interface opens, `fbnic_time_start()` refreshes the high bits and schedules the PTP worker. The worker periodically checks for refresh stalls, reads the high counter, stores a deliberately conservative cached high value, and returns the next refresh interval.

PTP `gettimex64` reads high/low/high under `time_lock` until the high word is stable, adds the software offset, and returns a timespec. `settime64` reads the device counter and changes only the software offset. `adjtime` adjusts that offset. `adjfine` computes and writes a new fixed-point addend and triggers hardware addend update.

## Dependencies

The file depends on Linux PTP clock APIs, jiffies, timers, bitfield helpers, and limits. Driver-local dependencies include `fbnic.h`, CSR definitions, netdev-private time fields, and CSR read/write accessors.

## Integration Points

- PCI probe calls `fbnic_ptp_setup()` after netdev allocation and destroys it on remove or late failure.
- Netdev open/stop calls `fbnic_time_start()` and `fbnic_time_stop()`.
- TX/RX datapath uses the cached high bits and software offset to convert descriptor 40-bit timestamps to PHC nanoseconds.
- Hardware timestamp filter configuration in netdev/RPC determines which packets receive timestamps; this file provides the clock basis.

## Risks

- The conversion scheme relies on periodic refresh being much faster than 40-bit nanosecond wrap. Stalled refresh is warned about but can degrade timestamp reconstruction.
- `time_offset` needs seqcount-style protection for 32-bit machines; all readers must use `time_seq` correctly.
- Hardware presence checks happen after some reads. If MMIO disappears mid-operation, callbacks may return `-EIO` after partially reading stale values.
- Addend programming is clock-rate-specific to `FBNIC_CLOCK_FREQ`.

## Test/Build Signals

- Build with PTP clock support enabled and confirm callback signatures match the kernel version.
- Runtime tests should register a PHC, run `phc2sys` or `testptp` style get/set/adj operations, and verify no refresh-stall warnings under normal service.
- Packet timestamp tests should compare RX/TX hardware timestamps against PHC time before and after `settime` and frequency adjustment.
