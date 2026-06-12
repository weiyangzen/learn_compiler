# Research: sources/linux/drivers/net/ethernet/renesas/ravb_ptp.c

## Purpose
`ravb_ptp.c` implements the PTP 1588 clock support for Renesas Ethernet AVB hardware. It registers the PHC, adjusts frequency and time, reads/writes the hardware gPTP timer, manages one external timestamp channel, manages one periodic output channel, and services gPTP interrupts.

## Important APIs and Data Structures
- `ravb_ptp_info` is the `struct ptp_clock_info` template registered for each capable netdevice.
- `ravb_ptp_init()`, `ravb_ptp_stop()`, and `ravb_ptp_interrupt()` are the API consumed by `ravb_main.c`.
- `struct ravb_ptp` in `ravb.h` stores the registered clock, addends, external timestamp state, and perout state.
- `ravb_ptp_tcr_request()`, `ravb_ptp_time_read()`, `ravb_ptp_time_write()`, and `ravb_ptp_update_compare()` are the low-level timer request and compare helpers.
- PTP operations include `adjfine`, `adjtime`, `gettime64`, `settime64`, and `enable`.

## Control Flow
Initialization copies `ravb_ptp_info` into the private instance, reads the default GTI addend, switches GCCR timer clock selection under the driver spinlock, and registers the PTP clock. `gettime64()` captures hardware time by issuing a GCCR capture request and reading `GCT0..GCT2`. `settime64()` resets the timer, writes offset registers, and requests load-to-time. `adjfine()` computes an adjusted GTI addend from scaled ppm and loads it when GCCR accepts a load-time-increment request. `adjtime()` reads current time, adds a delta, and writes it back.

For external timestamp and periodic output enable requests, the driver validates index 0, updates local state, and masks/unmasks the appropriate gPTP interrupt bits depending on whether the hardware uses combined interrupt control or separate enable/disable registers. `ravb_ptp_interrupt()` reads GIS masked by GIC, emits a `PTP_CLOCK_EXTTS` event for capture, advances and reloads the compare target for periodic output, and clears GIS status.

## Dependencies
The file depends on `ravb.h` for register definitions, `struct ravb_private`, the shared spinlock, and accessors. It depends on the kernel PTP clock framework, time conversion helpers, and the AVB main driver's runtime state. The caller must hold the AVB driver lock for interrupt service and low-level helpers that touch multi-register timer state.

## Integration Points
`ravb_main.c` calls `ravb_ptp_init()` during open and ring reconfiguration, `ravb_ptp_stop()` during close, timeout recovery, ring resizing, and WOL transitions, and `ravb_ptp_interrupt()` from the AVB interrupt handler. `ravb_get_ts_info()` reports the PTP clock index and timestamping capabilities from this registration. The TX timestamp path in `ravb_main.c` matches descriptor tags with timestamp FIFO entries and complements this clock support.

## Risks
The hardware request protocol can return `-ETIMEDOUT` or `-EBUSY`, so callers must tolerate failed time operations. Multi-register reads and writes require the shared spinlock; missing locking can produce torn timestamps or conflicting GCCR requests. Perout start and period are limited to 32-bit nanosecond values. `ravb_ptp_stop()` unregisters `priv->ptp.clock`; paths that query clock index after stop must avoid stale use. Interrupt mask handling differs by hardware capability and must match `irq_en_dis`.

## Test and Build Signals
Build coverage comes through `CONFIG_RAVB`, since this file is linked into `ravb.o`. Runtime signals include PHC registration, `ethtool -T` reporting a PHC index, successful `gettime64`/`settime64`/`adjfine`/`adjtime` operations through PTP tools, external timestamp events, periodic output rearming, TX timestamp delivery from the main driver, and clean clock unregister on close/remove.
