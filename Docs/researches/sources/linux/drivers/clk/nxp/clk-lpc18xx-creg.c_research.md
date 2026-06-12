# Research: sources/linux/drivers/clk/nxp/clk-lpc18xx-creg.c

## Purpose
Exposes the LPC18xx/43xx configuration-register low-frequency clocks: a 32 kHz oscillator gate and a derived 1 kHz clock.

## Important APIs/Data Structures
- `struct clk_creg_data` stores the per-clock name, syscon regmap, enable mask, and selected `clk_ops`.
- `clk_creg_32k_prepare()` powers up and unresets the 32 kHz oscillator, then sleeps 2.5 seconds because no status bit exists.
- `clk_creg_1k_recalc_rate()` models the 1 kHz output as a divide-by-32 derivative of the 32 kHz parent.
- `lpc18xx_creg_clk_init()` registers an early provider exposing only the 32 kHz clock, while `lpc18xx_creg_clk_probe()` later adds the 1 kHz child.
- `builtin_platform_driver(lpc18xx_creg_clk_driver)` supplies the probe-time provider.

## Control Flow
During early OF clock init the file registers just the 32 kHz source so dependent code can resolve it. Later, the platform driver probes, reuses that early clock handle, registers the 1 kHz derivative, and re-publishes the full one-cell provider.

## Dependencies
Depends on the parent syscon regmap, the platform bus, and one DT parent clock that supplies the raw 32 kHz source.

## Integration Points
Bridges the always-available DT clock world and a later probed platform driver so consumers can resolve low-frequency clocks before the full driver stack is alive.

## Risks
The 32 kHz start-up delay is a blind `msleep(2500)`, so boot time and correctness both depend on undocumented analog behavior. The split early/probe provider arrangement must keep the early clock pointer alive until the later provider takes over.

## Test/Build Signals
Build coverage is `CONFIG_ARCH_LPC18XX`. Runtime validation should include resolving the 32 kHz clock during early boot, later resolution of the 1 kHz clock after probe, and correct prepare/enable behavior around the long oscillator startup delay.
