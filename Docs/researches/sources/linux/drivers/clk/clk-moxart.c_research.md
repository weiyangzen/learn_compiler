# Research: sources/linux/drivers/clk/clk-moxart.c

## Purpose
Implements two simple early DT clock providers for Moxa ART SoCs: one PLL-derived fixed-factor clock and one APB fixed-factor clock derived from hardware strap/register values.

## Important APIs/data structures
- `moxart_of_pll_clk_init()` and `moxart_of_apb_clk_init()`: the only two registration entry points.
- Each path registers a `clk_hw` fixed-factor clock and then publishes it through `of_clk_add_hw_provider()`.

## Control flow
- Both init functions read `clock-output-names` and parent name from DT, map the device register space with `of_iomap()`, read a small field from a fixed offset, then unmap the space.
- PLL path reads multiplier bits at `base + 0x30`, obtains the parent clock, and registers `name = parent * mul`.
- APB path reads a selector at `base + 0xc`, maps it through `div_idx[]`, doubles the result, obtains the parent clock, and registers `name = parent / div`.
- Both functions also register a clkdev mapping and are wired into early boot via `CLK_OF_DECLARE`.

## Dependencies
- Common clock framework fixed-factor helpers.
- DT address helpers and clkdev registration.
- Raw MMIO access for simple strap decoding.

## Integration points
- Consumers resolve these clocks directly from DT nodes with compatible strings `moxa,moxart-pll-clock` and `moxa,moxart-apb-clock`.
- The code assumes the parent clock already exists and is discoverable through the node's first parent phandle.

## Risks
- The retrieved parent `struct clk *` values are only used as a validity check; naming and rate derivation rely on the DT parent name.
- Register decode logic is hard-coded to fixed offsets and bit patterns with no validation beyond a simple range clamp in the APB path.
- No unregister/cleanup path exists because this is early boot `CLK_OF_DECLARE` code.

## Test/build signals
- Small early-init-only implementation with no local tests.
- Reliability mainly comes from the narrow fixed-factor scope.
