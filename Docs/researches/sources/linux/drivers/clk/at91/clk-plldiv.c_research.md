# Research: sources/linux/drivers/clk/at91/clk-plldiv.c

## Purpose
This file implements the simple AT91 `plladiv` clock, which is effectively a 1x-or-1/2x view of PLLA controlled by the `AT91_PMC_PLLADIV2` bit in `MCKR`.

## Important APIs/Data Structures
- `struct clk_plldiv` stores only the PMC regmap because the hardware state is encoded directly in `MCKR`.
- `clk_plldiv_recalc_rate()`, `clk_plldiv_determine_rate()`, and `clk_plldiv_set_rate()` cover the full behavior surface.
- `at91_clk_register_plldiv()` is the public constructor used by several SoC setup files and the old DT compatibility path.

## Control Flow
- Recalc reads `AT91_PMC_MCKR`; if `AT91_PMC_PLLADIV2` is set it reports half the parent rate, otherwise the full parent rate.
- Determine-rate snaps requests to whichever of `parent` or `parent/2` is closest, using the same nearest-choice logic seen in other simple AT91 divider drivers.
- Set-rate accepts only those two exact outputs and updates the single divider bit accordingly.
- Registration creates a one-parent clock with `CLK_SET_RATE_GATE`, suitable for use between `pllack` and clocks like `masterck_pres`.

## Dependencies
- Linux common clock framework.
- PMC register definitions for `MCKR` and `AT91_PMC_PLLADIV2`.
- SoC setup files such as `at91sam9g45.c`, `at91sam9n12.c`, `at91sam9x5.c`, and `sama5d2.c`.

## Integration Points
- Serves as the intermediate exported clock `plladivck` in older AT91 SoC setup files.
- Provides a simplified, consumer-visible divider stage rather than forcing every downstream clock to interpret `AT91_PMC_PLLADIV2` itself.
- Is also exposed through the legacy standalone OF binding path in `dt-compat.c`.

## Risks
- The hardware only supports two rates, but the generic rate API can make it look more flexible than it is.
- The divider lives in `MCKR`, so other master-clock writers must preserve the `PLLADIV2` bit when updating unrelated fields.
- There is no context save/restore callback here; correctness after resume depends on broader PMC state retention.

## Test/Build Signals
- Build signal: successful compile against the AT91 PMC divider bit definitions.
- Runtime signal: `set_rate()` should only succeed for `parent` or `parent/2`, and `recalc_rate()` should match the hardware bit.
- Integration signal: master-clock parents using `plladivck` should observe the expected halving behavior when the bit is set.
- Failure signal: any other requested rate returns `-EINVAL` immediately.
