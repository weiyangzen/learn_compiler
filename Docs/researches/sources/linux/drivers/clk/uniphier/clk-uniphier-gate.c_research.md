# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-gate.c

## Purpose
This file implements UniPhier gate clocks backed by a single regmap bit. It provides basic enable/disable/is_enabled operations and a descriptor-driven registration helper.

## Important APIs/data structures
- `struct uniphier_clk_gate`: runtime object containing `clk_hw`, regmap, register offset, and bit index.
- `uniphier_clk_gate_endisable()`: shared bit-write helper.
- `uniphier_clk_gate_enable()`, `uniphier_clk_gate_disable()`, `uniphier_clk_gate_is_enabled()`: runtime ops.
- `uniphier_clk_register_gate()`: allocator/registrar.

## Control flow
Registration allocates the runtime gate object, fills parent linkage and optional `CLK_SET_RATE_PARENT`, stores regmap/reg/bit, and registers the clock with `devm_clk_hw_register()`.

At runtime, enable/disable write a single bit in the target register. Disable logs a warning on failure but returns no status because the CCF disable callback is `void`. `is_enabled()` reads the register and returns the bit state.

## Dependencies
- Regmap.
- Common clock framework.
- `clk-uniphier.h` gate descriptor definitions.

## Integration points
- Gate descriptors dominate the MIO, peripheral, and system data tables.
- `clk-uniphier-core.c` dispatches gate descriptors to this helper.

## Risks
- Disable and is_enabled paths only warn on read/write failures, so callers may observe stale state.
- Parent propagation policy is data-driven; a wrong parent name can make gating appear to work while rate lineage is wrong.

## Test/build signals
- Build signal: primitive registration helper compiled into the UniPhier clock stack.
- Runtime signal: gate state should mirror the configured register bit with warnings on regmap failures.
