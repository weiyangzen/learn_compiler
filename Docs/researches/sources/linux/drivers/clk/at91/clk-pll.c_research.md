# Research: sources/linux/drivers/clk/at91/clk-pll.c

## Purpose
This file implements the classic AT91 PLL driver used by older SoCs. It covers PLLA/PLLB-style blocks with integer divider and multiplier fields, lock polling, output-range validation, and suspend-state validation.

## Important APIs/Data Structures
- `struct clk_pll` caches the PLL ID, divider, multiplier, selected output-range index, layout, characteristics, and PM snapshot.
- `clk_pll_get_best_div_mul()` is the central search routine for finding the closest valid divider/multiplier pair that satisfies both input and output constraints.
- `clk_pll_prepare()` programs the actual PLL register, optional `PLLICPR` values, and waits for the lock bit.
- Exported layout descriptors (`at91rm9200_pll_layout`, `at91sam9g45_pll_layout`, `at91sam9g20_pllb_layout`, `sama5d3_pll_layout`) define bit placements for different hardware families.
- `at91_clk_register_pll()` is the constructor used by SoC setup and DT compatibility code.

## Control Flow
- Registration reads the current hardware register to seed cached divider/multiplier values, then registers the clock.
- `determine_rate()` delegates entirely to `clk_pll_get_best_div_mul()`, which bounds input rate, derives candidate divider ranges, scans for the closest multiplier match, and rejects rates that do not land in any permitted output range bucket.
- `set_rate()` reruns the same search but stores the winning divider, multiplier, and output index into the clock object.
- `prepare()` compares cached parameters against current hardware, optionally updates `PLLICPR`, writes the PLL register with divider, count, range, and multiplier, then polls until the PLL lock status bit appears.
- Save/restore captures the parent rate, realized output rate, and ready state, then restore only warns if firmware failed to preserve expected programming.

## Dependencies
- Linux common clock framework and AT91 PMC register definitions for classic PLL blocks.
- Regmap access to PMC registers, including `AT91_PMC_PLLICPR`.
- SoC-specific `clk_pll_characteristics` tables defined in setup files such as `at91sam9g45.c`, `at91sam9n12.c`, `at91sam9x5.c`, and `sama5d2.c`.
- DT compatibility glue in `dt-compat.c` for standalone legacy clock nodes.

## Integration Points
- This file underpins the older half of the AT91 family, while newer sam9x60/sam9x7 parts switch to `clk-sam9x60-pll.c`.
- Master clocks, PLL dividers, and USB/UTMI paths often consume the outputs created here.
- The SoC setup files supply the semantic policy by choosing input/output ranges, `out` codes, and `icpll` tables; this driver enforces that policy generically.
- Suspend/resume PMC context logic calls into the save/restore callbacks defined here.

## Risks
- The rate search uses integer arithmetic and range buckets; subtle changes to characteristics tables can invalidate previously reachable rates.
- Restore behavior only warns about firmware drift instead of reprogramming the PLL, so resume correctness depends on low-level firmware preserving PMC state.
- PLL lock polling is busy-wait based and has no explicit timeout here, making hardware non-lock conditions especially problematic.
- The code assumes only PLL IDs 0 and 1 are valid (`PLL_MAX_ID`), so SoC setup must not route newer hardware through this implementation.

## Test/Build Signals
- Build signal: the file must compile alongside all referenced layout descriptors and characteristic structures.
- Runtime signal: successful rate changes should update cached divider/multiplier values and assert the corresponding PLL lock bit during prepare.
- Integration signal: downstream consumers such as `plladiv`, master clocks, and USB clocks should see rates consistent with the selected divider/multiplier pair.
- Failure signal: invalid requested rates return `-ERANGE` or `-EINVAL`, preventing illegal PLL programming from reaching hardware.
