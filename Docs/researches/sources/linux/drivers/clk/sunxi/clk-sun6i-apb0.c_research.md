# Research: sources/linux/drivers/clk/sunxi/clk-sun6i-apb0.c

## Purpose
Implements the base APB0 divider clock for Allwinner A31. The hardware encoding is irregular, so the driver exposes it through a divider table rather than a pure power-of-two divider.

## Important APIs/data structures
- `sun6i_a31_apb0_divs[]`: register-value to divisor mapping, including two encodings for divide-by-2.
- `sun6i_a31_apb0_clk_probe()`: maps the register and registers the clock.
- `clk_register_divider_table()`: CCF helper used for the clock itself.

## Control flow
At probe, the driver maps resource 0, resolves the parent clock, optionally overrides the default clock name from `clock-output-names`, then registers a divider-table clock on bits `[1:0]` of the mapped register. If registration succeeds, it publishes the clock as a simple OF provider.

## Dependencies
- Platform device probing and OF matching for `allwinner,sun6i-a31-apb0-clk`.
- CCF divider-table support.
- Resource mapping through `devm_platform_ioremap_resource()`.

## Integration points
- Supplies an APB0 bus clock to downstream peripheral gate blocks.
- Depends on DT to provide one parent clock.
- Registered as a simple, single-clock provider with `of_clk_src_simple_get`.

## Risks
- Minimal validation: if the DT parent is wrong, all downstream APB0 consumers inherit incorrect timing.
- There is no custom recalc logic; correctness depends entirely on the table matching the hardware encoding.
- No explicit cleanup on provider registration failure beyond managed resources and returning the error.

## Test/build signals
- Built as a builtin platform driver.
- Expected runtime signal is a working APB0 clock provider with proper divide-by-2 behavior for register values `0` and `1`.
- No dedicated tests; integration is validated indirectly by APB0 peripheral functionality.
