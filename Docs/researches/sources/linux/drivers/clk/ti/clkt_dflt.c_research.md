# Research: sources/linux/drivers/clk/ti/clkt_dflt.c

## Purpose
This file implements the default OMAP gate-style enable/disable/is_enabled behavior for `clk_hw_omap` clocks. It also contains helper logic for finding companion and IDLEST registers and waiting for module readiness after a clock is enabled.

## Important APIs/data structures
- `_wait_idlest_generic()`: fallback polling loop for modules whose IDLEST register is outside the CM block.
- `_omap2_module_wait_ready()`: central readiness path that uses `find_companion`, `find_idlest`, and low-level CM helpers.
- `omap2_clk_dflt_find_companion()`: derives FCLKEN/ICLKEN companion register.
- `omap2_clk_dflt_find_idlest()`: derives default IDLEST location and polarity.
- `omap2_dflt_clk_enable()`, `omap2_dflt_clk_disable()`, `omap2_dflt_clk_is_enabled()`: default gate operations.
- `clkhwops_wait`: default `clk_hw_omap_ops` with `find_idlest` and `find_companion`.

## Control flow
Enable path starts in `omap2_dflt_clk_enable()`. It optionally enables the clockdomain, sets or clears the enable bit depending on `INVERT_ENABLE`, performs a readback barrier, and if the clock has `find_idlest` ops, waits for the module to become ready.

The readiness path may first inspect a companion clock; if the companion is off, it skips waiting. Otherwise it resolves the IDLEST register and either delegates to low-level CM wait helpers or falls back to `_wait_idlest_generic()`.

Disable clears the bit and optionally disables the clockdomain. `omap2_dflt_clk_is_enabled()` reads the same register and normalizes `INVERT_ENABLE`.

## Dependencies
- `ti_clk_ll_ops` for raw register access, CM register splitting, and module-ready waits.
- `ti_clk_get_features()` for IDLEST polarity and clockdomain-control flags.
- `clock.h` definitions of `clk_hw_omap` and `clk_hw_omap_ops`.

## Integration points
- `gate.c`, `interface.c`, and composite gate paths use these ops directly.
- Specialized interface-clock ops in `clkt_iclk.c` and platform-specific wait ops build on the same helper contracts.
- Clockdomain control in `clockdomain.c` complements the enable/disable path here.

## Risks
- Companion/IDLEST derivation is legacy and register-layout-dependent; nonstandard modules need custom callbacks or readiness checks become wrong.
- Enable success can be reported even if the module never leaves idle when `find_idlest` is absent.
- The fallback busy-wait loop uses a large microsecond timeout and can stretch boot latency on broken hardware.

## Test/build signals
- Build signal: exports default gate functions and `clkhwops_wait` for other TI files.
- Runtime signal: broken modules show `didn't enable in 100000 tries` or similar readiness failures.
- Runtime signal: clocks with `INVERT_ENABLE` should still report correct state through `is_enabled`.
