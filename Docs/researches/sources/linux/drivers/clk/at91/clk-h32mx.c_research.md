# Research: sources/linux/drivers/clk/at91/clk-h32mx.c

## Purpose
This file implements the SAMA5D4/SAMA5D2-style `h32mx` clock, a simple master-bus derivative that can run either at the parent rate or at half the parent rate, with an explicit 90 MHz ceiling warning.

## Important APIs/Data Structures
- `struct clk_sama5d4_h32mx` stores only the PMC regmap because the clock state is read directly from `AT91_PMC_MCKR`.
- `H32MX_MAX_FREQ` encodes the driver’s soft frequency ceiling.
- `clk_sama5d4_h32mx_recalc_rate()`, `clk_sama5d4_h32mx_determine_rate()`, and `clk_sama5d4_h32mx_set_rate()` implement the full behavior surface.
- `at91_clk_register_h32mx()` is the public constructor.

## Control Flow
- Recalc reads `AT91_PMC_MCKR`; if `AT91_PMC_H32MXDIV` is set it reports `parent/2`, otherwise it reports the full parent rate.
- Determine-rate snaps the request to either the parent rate or half the parent rate, choosing whichever is closer while respecting the trivial two-choice hardware model.
- Set-rate validates that the requested rate is exactly one of those two possibilities, then toggles `AT91_PMC_H32MXDIV` accordingly.
- Registration allocates the object, sets a single parent, uses `CLK_SET_RATE_GATE`, and registers the clock with the common clock framework.

## Dependencies
- AT91 PMC register definitions and regmap access.
- Linux common clock framework for standard `clk_ops` registration.
- SoC setup files like `sama5d2.c` that place `h32mxck` in the wider clock tree.

## Integration Points
- Exposed as a parent for selected 32-bit peripheral clocks that need a lower-frequency bus domain than `masterck_div`.
- Rate policy is deliberately narrow, so peripheral setup code must treat this as a 1x/0.5x selector rather than a general divider.
- Warning messages from this driver are one of the few runtime signals if a setup path feeds H32MX above the documented ceiling.

## Risks
- The driver only warns on overclock rather than rejecting it, so misconfigured upstream master rates can still push the bus above the expected maximum.
- Because state is derived directly from `MCKR`, any concurrent writer touching nearby bits must preserve `AT91_PMC_H32MXDIV`.
- Consumers may assume arbitrary divider support because the object implements generic rate APIs, but the hardware only supports two rates.

## Test/Build Signals
- Build signal: clean compilation against `AT91_PMC_H32MXDIV` and the generic clock framework.
- Runtime signal: `recalc_rate()` should mirror the hardware divider bit, and `set_rate()` should succeed only for `parent` or `parent/2`.
- Integration signal: peripherals wired to `h32mxck` should observe the expected half-rate cap when the divider bit is set.
- Failure signal: unsupported target rates return `-EINVAL`, surfacing wrong consumer expectations immediately.
