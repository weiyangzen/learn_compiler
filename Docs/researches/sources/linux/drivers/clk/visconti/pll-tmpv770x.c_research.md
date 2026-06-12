# Research: sources/linux/drivers/clk/visconti/pll-tmpv770x.c

## Purpose
This file declares the TMPV770x PLL instances and supported rates, then registers them during early DT clock setup.

## Important APIs/Data Structures
- `pipll0_rates[]`, `piddrcpll_rates[]`, `pivoifpll_rates[]`, and `piimgerpll_rates[]` enumerate legal PLL settings.
- `pll_info[]` maps clock IDs to names, parents, register offsets, and rate tables.
- `tmpv770x_setup_plls()` maps registers, allocates a `visconti_pll_provider`, registers three fixed-rate PLLs, and hands the programmable ones to `visconti_register_plls()`.

## Control Flow
- `CLK_OF_DECLARE(tmpv770x_plls, ...)` runs during DT clock init for the `toshiba,tmpv7708-pipllct` compatible.
- It maps the controller base, initializes provider storage, seeds fixed-rate PLL outputs, and registers programmable PLLs using the generic helper layer.

## Dependencies
- Depends on the generic Visconti PLL helper API, OF address mapping, and TMPV770x clock binding IDs.

## Integration Points
- Supplies parent PLL clocks consumed later by `clkc-tmpv770x.c`.
- Publishes clocks into the one-cell provider owned by `visconti_pll_provider`.

## Risks
- If `visconti_init_pll()` fails, the mapped register window is unmapped, but there is no cleanup for partially registered fixed-rate clocks in later failure scenarios.
- Rate tables are fixed and discrete; unsupported frequency requests cannot be approximated beyond what the generic helper chooses.

## Test/Build Signals
- Build success requires OF early clock infrastructure and the generic Visconti PLL object.
- Runtime signal is successful `CLK_OF_DECLARE` registration and later visibility of named PLLs as clock parents.
