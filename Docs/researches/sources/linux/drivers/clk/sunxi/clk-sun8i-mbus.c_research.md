# Research: sources/linux/drivers/clk/sunxi/clk-sun8i-mbus.c

## Purpose
Builds the A23 MBUS clock as a composite clock made from a mux, divider, and gate in one register. The MBUS is marked critical because memory-bus availability is fundamental for system operation.

## Important APIs/data structures
- `struct clk_mux`, `struct clk_divider`, `struct clk_gate`: allocated separately and combined into a composite clock.
- `sun8i_a23_mbus_setup()`: OF init entry point.
- `clk_register_composite()`: joins the mux/divider/gate pieces.
- `SUN8I_MBUS_*` constants: register layout for enable, mux, and divider fields.

## Control flow
At boot, `sun8i_a23_mbus_setup()` counts parents from DT, allocates a parent-name array, maps the register block, allocates clock component structs, fills their register offsets and shared spinlock pointers, then registers a composite clock with `CLK_IS_CRITICAL`. On success it publishes the clock provider and frees only the deep-copied parent-name array. On failure it unwinds most allocations manually.

## Dependencies
- OF-only clock declaration.
- Generic CCF composite, mux, divider, and gate ops.
- Shared spinlock for coherent register updates.

## Integration points
- Compatible string: `allwinner,sun8i-a23-mbus-clk`.
- Consumers see a single output clock, but internally parent selection, division, and gating share one register.
- The critical flag prevents late disabling by the framework.

## Risks
- The file explicitly notes a leak risk on composite-clock unregister failure paths.
- Manual allocation and unwinding across three component objects is fragile.
- If DT parent count or names are wrong, the composite still may register with invalid parent metadata.

## Test/build signals
- Built via `CLK_OF_DECLARE`.
- The strongest runtime signal is a permanently enabled MBUS clock with correct parent/divider behavior.
- No direct tests; stability of DRAM and MBUS consumers is the practical verification path.
