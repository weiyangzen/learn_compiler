# Research: sources/linux/drivers/clk/mstar/clk-msc313-mpll.c

## Purpose
- Implements the MSC313 MPLL block as a read-only PLL clock plus a set of fixed-factor derived outputs.

## Important APIs/Data Structures
- `struct msc313_mpll` owns regmap fields for input divider, loop dividers, output divider, and a onecell provider.
- `msc313_mpll_regmap_config` describes the 16-bit MMIO regmap layout with stride 4.
- `msc313_mpll_recalc_rate()` reconstructs the PLL output from the regmap field values.

## Control Flow
- Probe maps the block, creates a regmap, allocates regmap fields, allocates onecell provider storage, registers the root MPLL clock, then registers fixed-factor child clocks named `..._div_<n>`.
- The exported onecell provider places the raw MPLL clock at index 0 and the derived dividers in subsequent slots.

## Dependencies
- Uses the regmap MMIO layer, common clock framework, and platform bus.
- Build-time dependency on `REGMAP_MMIO` is declared in Kconfig.

## Integration Points
- Bound through `builtin_platform_driver()` to `mstar,msc313-mpll`.
- Publishes a onecell OF clock provider for consumers that need either the raw MPLL or one of the predefined divided outputs.

## Risks
- There is no `set_rate` support; the driver assumes firmware/bootloader already programmed the MPLL correctly.
- The output-divider handling uses `max(output_div, 1U)` rather than the static `output_dividers[]` table in rate calculation, so the raw root-rate formula and named fixed-factor outputs must be interpreted separately.

## Test/Build Signals
- Build signal: builtin platform driver.
- Runtime signal: probe returns specific regmap/regmap-field allocation errors, which makes bring-up failures diagnosable.
