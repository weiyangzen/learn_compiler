# Research: sources/linux/drivers/clk/at91/clk-smd.c

## Purpose
This file implements the AT91SAM9x5 SMD clock, a small divider-plus-parent-select clock used for the SMD system domain.

## Important APIs/Data Structures
- `struct at91sam9x5_clk_smd` stores the PMC regmap.
- `SMD_DIV_SHIFT` and `SMD_MAX_DIV` define the encoded divider field.
- `at91sam9x5_clk_smd_recalc_rate()`, `determine_rate()`, `get_parent()`, `set_parent()`, and `set_rate()` implement the full behavior.
- `at91sam9x5_clk_register_smd()` is the constructor used by SoC setup and old DT compatibility code.

## Control Flow
- Recalc reads `AT91_PMC_SMD`, extracts the divider field, and returns `parent/(div+1)`.
- Determine-rate snaps the request to the closest achievable `parent/div` result within the hardware’s maximum divider range.
- Parent selection toggles `AT91_PMC_SMDS`, allowing only parent index 0 or 1.
- Set-rate requires an exact integer divisor in range and writes `(div-1)` into the divider field.
- Registration exposes the clock with both `CLK_SET_RATE_GATE` and `CLK_SET_PARENT_GATE`.

## Dependencies
- Linux common clock framework and AT91 PMC SMD register definitions.
- SoC setup files like `at91sam9x5.c` that select the two parents for this clock.
- Legacy DT compatibility support in `dt-compat.c`.

## Integration Points
- Serves as the parent for the `smdck` system clock on sam9x5-class devices.
- Sits on top of two higher-level parents, commonly `plladivck` and `utmick`, so it bridges regular clock-tree sources into a dedicated SMD domain.

## Risks
- Only two parents are valid, but misuse of parent arrays at registration time would not be caught beyond runtime `index > 1` checks.
- The rate API implies flexible scaling, but hardware only supports one small linear divider and one parent-select bit.
- No context save/restore callbacks are present, so resume behavior depends on broader PMC state retention.

## Test/Build Signals
- Build signal: successful compile against `AT91_PMC_SMD` field definitions.
- Runtime signal: `recalc_rate()` should reflect the current divider and selected parent, and `set_parent()` should toggle only `AT91_PMC_SMDS`.
- Integration signal: the `smdck` system clock should track this object as its direct parent on sam9x5 SoCs.
- Failure signal: unsupported parent indices or non-integer/non-range divisors return `-EINVAL`.
