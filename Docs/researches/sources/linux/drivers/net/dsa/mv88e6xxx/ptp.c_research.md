# Research: sources/linux/drivers/net/dsa/mv88e6xxx/ptp.c

## Purpose

This file implements PTP hardware clock support for mv88e6xxx devices. It wraps hardware timestamp counters in Linux `cyclecounter` and `timecounter` abstractions, registers a PTP clock, supports frequency/time adjustment, handles external timestamp capture on supported devices, and schedules overflow maintenance work.

## Important APIs and Data Structures

- `struct mv88e6xxx_cc_coeffs` stores clock conversion coefficients for 4 ns, 8 ns, and 10 ns raw counter periods.
- `mv88e6165_ptp_ops`, `mv88e6352_ptp_ops`, and `mv88e6390_ptp_ops` describe per-family timestamp registers, filter support, external timestamp hooks, and hwtstamp hooks.
- `mv88e6xxx_ptp_setup()` initializes `chip->tstamp_cc`, `chip->tstamp_tc`, delayed work, `chip->ptp_clock_info`, optional PTP CPU port routing, and registers the PHC.
- `mv88e6xxx_ptp_free()` cancels work and unregisters the PHC.
- PTP callbacks include `mv88e6xxx_ptp_adjfine()`, `mv88e6xxx_ptp_adjtime()`, `mv88e6xxx_ptp_gettime()`, `mv88e6xxx_ptp_settime()`, and `mv88e6352_ptp_enable()`.

## Control Flow

Setup first reads the TAI clock period and selects conversion coefficients. It initializes a 32-bit cyclecounter backed by a chip-specific raw clock read callback, initializes the timecounter to real time, registers delayed work, fills `ptp_clock_info`, optionally programs the PTP CPU destination port, and registers the PTP clock. The overflow delayed work periodically reads the PHC so the software timecounter does not miss 32-bit hardware counter wraparound.

External timestamp enablement locates a PTP pin, configures the GPIO function for event request input, schedules polling work, and programs capture edge behavior. The event work reads TAI status, checks error/valid bits, converts the raw timestamp through the timecounter, reports `PTP_CLOCK_EXTTS`, clears the valid bit, and reschedules itself.

## Dependencies

The file depends on `chip.h`, `global1.h`, `global2.h`, `hwtstamp.h`, and `ptp.h`. It calls AVB TAI operations through `chip->info->ops->avb_ops`, GPIO operations through `chip->info->ops->gpio_ops`, hardware timestamp helpers such as `mv88e6352_hwtstamp_port_enable()`, and DSA helpers for CPU port selection.

## Integration Points

The exported `mv88e6xxx_ptp_ops` structures are selected by chip descriptions. The PHC integrates with Linux PTP core through `ptp_clock_register()`. Hardware timestamping integrates with hwtstamp code via `port_enable`, `port_disable`, filter masks, and `do_aux_work`. GPIO pin configuration exposes external timestamp input through PTP pin descriptors.

## Risks

Clock coefficient selection depends on a successful and expected TAI clock period read; unexpected periods fail setup. Register locking is required around timecounter operations and TAI accesses to avoid inconsistent reads. External timestamp polling can miss events if hardware reports an error or if the delayed work interval is too slow for the event rate. `mv88e6xxx_ptp_free()` must not be called with the register lock held because it synchronously cancels work.

## Test and Build Signals

Build with PTP and mv88e6xxx enabled verifies symbol integration. Runtime signals include PHC registration, `phc2sys`/`ptp4l` adjustment behavior, `ethtool -T` timestamp capability exposure through hwtstamp integration, external timestamp event delivery, and absence of overflow drift over long runs. Error logs around TAI period, TAI status, and PTP CPU destination programming are important diagnostics.
