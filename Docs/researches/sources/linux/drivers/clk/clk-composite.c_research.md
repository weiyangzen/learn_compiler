# Research: sources/linux/drivers/clk/clk-composite.c

## Purpose
Provides the generic common-clock-framework implementation for composite clocks that combine mux, rate, and gate subcomponents behind one `clk_hw`.

## Important APIs/data structures
- `struct clk_composite` is allocated internally and stores `mux_hw`, `rate_hw`, `gate_hw`, their ops, and synthesized composite ops.
- Wrapper callbacks such as `clk_composite_get_parent()`, `clk_composite_recalc_rate()`, and `clk_composite_enable()` forward work to the selected sub-block after rebinding `hw->clk`.
- Registration entry points include `clk_hw_register_composite()`, `clk_register_composite()`, and devm variants.

## Control flow
- `__clk_hw_register_composite()` validates the supplied sub-ops, builds a dynamic `clk_ops` table, initializes parent metadata, and registers the combined hardware clock.
- If both mux and rate blocks exist, `determine_rate()` can either stay on the current parent under `CLK_SET_RATE_NO_REPARENT` or iterate all parents to find the closest achievable rate.
- `set_rate_and_parent()` changes order depending on whether the old rate is above or below the target, minimizing transient overshoot.
- Unregister paths simply unregister the framework clock and free the composite wrapper.

## Dependencies
- Core CCF registration APIs and helper functions like `clk_hw_get_parent_by_index()` and `clk_hw_forward_rate_request()`.
- Optional devres support for managed composite registration.

## Integration points
- Used widely by SoC clock drivers that want a single clock object backed by generic mux/divider/gate helpers.
- Supports both parent-name arrays and `clk_parent_data`.

## Risks
- Correct behavior depends on callers supplying consistent sub-ops; missing required callbacks are caught, but semantic mismatches are not.
- The synthesized `determine_rate()` path can silently skip parents whose rate ops return errors, which is practical but can obscure misconfigured parents.
- `set_rate_and_parent()` assumes the sub-block implementations tolerate the chosen programming order.

## Test/build signals
- No direct tests live here.
- Extensive exported symbols and broad reuse across platform clock drivers are the main build/runtime signals.
