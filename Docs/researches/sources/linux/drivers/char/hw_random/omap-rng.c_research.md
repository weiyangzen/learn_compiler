# Research: sources/linux/drivers/char/hw_random/omap-rng.c

## Purpose
Supports several TI/Inside Secure RNG IP blocks behind one driver: legacy OMAP2/3, OMAP4-style blocks, and EIP76. It abstracts register maps and init/read/cleanup sequences via per-SoC pdata callbacks, then exposes a unified hwrng device with runtime PM and optional interrupt-based alarm recovery.

## Important APIs/Data Structures
- `struct omap_rng_pdata`: register map, output size, readiness callback, and SoC-specific init/cleanup hooks.
- `struct omap_rng_dev`: device state, MMIO base, clocks, `hwrng`, and selected pdata.
- `omap_rng_do_read()`: generic `hwrng.read` path that polls readiness, copies output bytes, and ACKs ready interrupts if present.
- SoC hooks: `omap2_rng_init/cleanup`, `omap4_rng_init/cleanup`, `eip76_rng_init()`, `omap4_rng_irq()`.

## Control Flow
- Probe allocates state, maps MMIO, enables runtime PM and clocks, selects pdata from DT or legacy defaulting, optionally requests an IRQ for OMAP4/EIP76 alarm handling, then registers the hwrng.
- Reads poll `pdata->data_present()` up to `RNG_DATA_FILL_TIMEOUT`, copy the block-sized output from `RNG_OUTPUT_0_REG`, and acknowledge interrupts when supported.
- OMAP4/EIP76 init programs refill cycles, FRO enable/detune registers, thresholds, and enables the TRNG.
- IRQ handler recovers from FRO shutdown overflow by clearing alarms, detuning disabled oscillators, reenabling them, and ACKing the interrupt.
- Suspend/resume routes through pdata cleanup/init and runtime PM.

## Dependencies
- Platform bus, DT matching, PM runtime, optional IRQs, optional clocks `NULL` and `"reg"`, raw MMIO access.
- OF compatibles select pdata: `ti,omap2-rng`, `ti,omap4-rng`, `inside-secure,safexcel-eip76`.

## Integration Points
- Registers platform driver `omap_rng`.
- Uses the hwrng core with quality `900`.
- Integrates with SoC PM and clock trees.

## Risks
- Clock enable error paths return before fully unwinding some PM state transitions.
- `__raw_readl/__raw_writel` assumes ordering semantics are sufficient for this hardware.
- Read path returns `0` on timeout/no data, which can look like a transient empty read rather than a hard fault.

## Test/Build Signals
- Positive probe signal: `Random Number Generator ver. %02x`.
- Build and runtime success depend on correct DT compatible, clock availability, and optional IRQ wiring for OMAP4/EIP76 overflow handling.
