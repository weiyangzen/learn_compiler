# Research: sources/linux/drivers/clk/aspeed/clk-aspeed.h

## Purpose
Declares shared data structures used by multiple Aspeed clock drivers to describe gated clocks, reset controllers, and SoC-specific PLL/divider policy.

## Important APIs/Data Structures
- `struct aspeed_gate_data`: gate bit, reset bit, names, flags.
- `struct aspeed_clk_gate`: `clk_hw`, regmap pointer, clock/reset bit indices, gate flags, spinlock.
- `struct aspeed_reset`: regmap plus embedded `reset_controller_dev`.
- `struct aspeed_clk_soc_data`: divider tables and PLL calculation callback.
- Container helpers: `to_aspeed_clk_gate`, `to_aspeed_reset`.

## Control Flow
This header provides the shared object layouts consumed by `clk-aspeed.c` and `clk-ast2600.c`. Runtime gate operations retrieve `struct aspeed_clk_gate` from `clk_hw`, while reset operations retrieve `struct aspeed_reset` from `reset_controller_dev`.

## Dependencies
- Includes common clock, kernel, reset-controller, and spinlock headers.
- Forward declares `struct clk_div_table` and `struct regmap`.

## Integration Points
- Lets older and G6 Aspeed drivers share reset/gate modeling without duplicating structures.
- `struct aspeed_clk_soc_data` abstracts SoC-specific divider tables and PLL decoding callbacks for AST2400 vs AST2500.

## Risks
- The gate structure is explicitly more complex than the generic `clk_gate`; any divergence from the expectations in the two C implementations can break container casting.
- `reset_idx` uses `s8`; more than 127 reset IDs would overflow, though current users stay below that.

## Test/Build Signals
- Build signal is successful compilation of all Aspeed driver variants against one shared header.
- Runtime signal is correct container conversion and lock usage in shared gate/reset code.
