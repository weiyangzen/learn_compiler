# Research: sources/linux/drivers/clk/aspeed/clk-ast2700.c

## Purpose
Implements a data-driven clock driver for AST2700 SCU0 and SCU1 blocks, covering fixed rates, fixed factors, custom PLLs, muxes, dividers, and both generic and Aspeed-specific gates.

## Important APIs/Data Structures
- Descriptor types:
  - `struct ast2700_clk_fixed_factor_data`
  - `struct ast2700_clk_gate_data`
  - `struct ast2700_clk_mux_data`
  - `struct ast2700_clk_div_data`
  - `struct ast2700_clk_pll_data`
  - `struct ast2700_clk_fixed_rate_data`
  - `struct ast2700_clk_display_fixed_data`
  - `struct ast2700_clk_info`
  - `struct ast2700_clk_data`
  - `struct ast2700_clk_ctrl`
- Large static descriptor tables: `ast2700_scu0_clk_info[]`, `ast2700_scu1_clk_info[]`.
- Custom registration helpers: `ast2700_clk_hw_register_fixed_display()`, `ast2700_clk_hw_register_hpll()`, `ast2700_clk_hw_register_pll()`, `ast2700_clk_hw_register_uartpll()`, `ast2700_clk_hw_register_misc()`, `ast2700_clk_hw_register_gate()`.
- Probe path: `ast2700_soc_clk_probe()`.

## Control Flow
Probe allocates controller state, maps the SCU resource, selects match data for SCU0 or SCU1, allocates a onecell clock array, optionally preconfigures SOC1 I3C clocking, then iterates the per-clock descriptor table. For each entry it dispatches by `clk->type`, resolves parent `clk_hw` pointers from already-created clocks, and registers the appropriate clock primitive. After all clocks are created, it registers the OF provider and creates an auxiliary device tied to the mapped base, which likely serves reset or related functionality outside this file.

## Dependencies
- Common clock framework registration APIs, including parent-hw variants.
- Platform resources and MMIO access.
- Auxiliary device framework through `devm_auxiliary_device_create()`.
- AST2700 binding IDs and any associated reset/auxiliary consumer outside this subset.

## Integration Points
- Splits support between `"aspeed,ast2700-scu0"` and `"aspeed,ast2700-scu1"` using separate descriptor arrays.
- Encodes parent relationships by clock ID arrays, making the driver declarative rather than hand-written topology code.
- Provides custom gate ops for clocks that require Aspeed-specific enable semantics while using generic gate registration for simpler cases.

## Risks
- The descriptor-driven creation order must match parent dependencies; a bad ordering or duplicate ID causes probe failure with `-EINVAL`.
- The driver mutates `mux->parent_hws[j]` inside descriptor-owned data during probe, so descriptors must remain writable and per-instance-safe.
- Successful probe depends on the auxiliary device creation path, so non-clock integration failures can block clock bring-up.

## Test/Build Signals
- Build signal is successful compile of the large descriptor tables and helper registrations.
- Runtime signals include platform probe success for both SCU nodes, OF provider registration, and correct clock instantiation by descriptor type.
