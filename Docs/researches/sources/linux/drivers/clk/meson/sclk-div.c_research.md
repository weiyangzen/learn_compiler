# Research: sources/linux/drivers/clk/meson/sclk-div.c

## Purpose
This helper implements a Meson sample-clock divider whose hardware treats register value zero as “gated” and positive values as a zero-based divider. It also supports the LR-clock variant where duty cycle is programmable through a separate high-time field.

## Important APIs/Data Structures
The key structure is `struct meson_sclk_div_data`, supplied by `sclk-div.h`, which stores the divider field, optional high-time field, and cached divider/duty state. Exported behavior is packaged in `meson_sclk_div_ops`. Internally, helpers such as `sclk_div_bestdiv()`, `sclk_div_set_duty_cycle()`, and `sclk_apply_divider()` centralize the device-specific arithmetic and register writes.

## Control Flow
`sclk_div_init()` initializes the regmap view, reads the current divider register, and caches either the active divider or a synthetic “max divider” if hardware starts disabled. Rate selection goes through `sclk_div_determine_rate()`, which either picks a local divider or, if `CLK_SET_RATE_PARENT` is set, iterates candidate divisors while asking the parent to round rates. Enabling writes the cached divider back into hardware, disabling writes zero, and duty-cycle changes update the optional `hi` field before or alongside divider programming.

## Dependencies
The code depends on the common clock framework, the Meson regmap wrapper in `clk-regmap.h`, and parameter accessors from `parm.h` through the header. It also relies on standard helper APIs such as `clk_hw_round_rate()`, `DIV_ROUND_*`, `clamp()`, and `clk_regmap_init()`.

## Integration Points
Other Meson clock controller files instantiate `struct clk_regmap` objects whose `.data` points at `meson_sclk_div_data` and whose `.ops` points at `meson_sclk_div_ops`. That makes this file an implementation module rather than a provider on its own. It is especially relevant for audio-style clocks where divider value and duty ratio both matter.

## Risks
The zero-means-disabled encoding is easy to mishandle if callers assume a normal one-based divider. Cached state can diverge from hardware if another agent rewrites registers behind the clock framework’s back. The parent-rate search loop uses unsigned long arithmetic carefully, but large requested rates or bad flags could still expose edge cases around overflow, clamping, and unexpectedly coarse duty-cycle granularity.

## Test/Build Signals
Build signals are the exported namespace symbol `meson_sclk_div_ops` and successful linkage into Meson clock providers. Runtime validation should exercise init from both enabled and disabled reset states, rate rounding with and without `CLK_SET_RATE_PARENT`, and duty-cycle readback for clocks with a valid `hi` field. In `clk_summary`, enabling should move the stored divider register away from zero and disabling should drop it back to zero without rate corruption.
