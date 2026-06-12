# Research: sources/linux/drivers/char/hw_random/xgene-rng.c

## Purpose
Drives the APM X-Gene RNG/EIP block, including alarm handling for health-test failures and FRO shutdown overflow recovery. It integrates as a platform hwrng using `data_present`/`data_read` callbacks and an IRQ-backed recovery path.

## Important APIs/Data Structures
- `struct xgene_rng_dev`: IRQ, MMIO base, hardware revision, datum size, failure counters/timestamps, timer, and device pointer.
- `xgene_rng_init_internal()`: programs refill cycles, alarm threshold, FRO configuration, clears status, and enables RNG plus alarm masks.
- `xgene_rng_chk_overflow()`: decodes failure bits and attempts recovery when FRO shutdown overflow occurs.
- `xgene_rng_data_present()` / `xgene_rng_data_read()`: poll `READY_MASK`, read up to four 32-bit words, and clear the ready bit.

## Control Flow
- Probe allocates state, maps registers, gets IRQ, requests the IRQ handler, enables the optional clock, stores context in the global hwrng object, registers the hwrng, and enables device wakeup.
- Init sets up the failure timer, reads revision/options for debug, then programs the block and sets `datum_size`.
- On interrupts, `xgene_rng_irq_handler()` calls `xgene_rng_chk_overflow()`, which logs statistical-test failures and tries to reinitialize stopped FROs. A timer clears the failure counter after an interval.
- Reads poll readiness with microsecond delays and then drain `datum_size` words.

## Dependencies
- Platform bus, optional clock, IRQ subsystem, timer API, ACPI/OF match tables, MMIO helpers, hwrng core.

## Integration Points
- OF compatible `apm,xgene-rng`, ACPI ID `APMC0D18`.
- Uses a shared global `xgene_rng_func` hwrng object with per-probe `priv` assignment.

## Risks
- Global hwrng object prevents clean multi-instance behavior.
- Overflow recovery tolerates repeated failures but may continue operating after serious health-test warnings.
- `failure_timer` manipulation and IRQ disable/enable in the timer callback need careful race scrutiny.

## Test/Build Signals
- Runtime debug prints revision/options when enabled.
- Failures show up as explicit `test ... failure` messages or IRQ/clock/probe errors.
