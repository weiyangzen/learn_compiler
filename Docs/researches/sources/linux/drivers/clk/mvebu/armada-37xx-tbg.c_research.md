# Research: sources/linux/drivers/clk/mvebu/armada-37xx-tbg.c

## Purpose
- Exposes the four Armada 37xx Time Base Generator outputs as fixed-factor clocks derived from a single parent reference clock.

## Important APIs/Data Structures
- `struct tbg_def` describes how to read `refdiv`, `fbdiv`, and VCO divider fields for each TBG output.
- `tbg_get_mult()` and `tbg_get_div()` decode the hardware register layout into fixed-factor multiplier/divider values.

## Control Flow
- Probe allocates onecell storage, resolves the single parent clock, maps the register block, computes multiplier/divider pairs for the four TBG outputs, registers them as fixed-factor clocks, and adds a provider.
- Remove unregisters the fixed-factor clocks and deletes the provider.

## Dependencies
- Uses platform bus, OF address helpers, and the common clock framework.

## Integration Points
- Bound to `marvell,armada-3700-tbg-clock`.
- Supplies the TBG parents consumed by `armada-37xx-periph.c`.

## Risks
- The decoder assumes the TBG register fields are stable and purely combinational; there is no validation for impossible field values.
- Parent resolution uses `clk_get(dev, NULL)`, so correct parent wiring depends on DT and probe ordering.

## Test/Build Signals
- Build signal: builtin platform driver.
- Runtime signal: registration errors are logged per TBG output name.
