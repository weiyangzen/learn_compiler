# Research: sources/linux/drivers/clk/pistachio/clk.c

## Purpose
Provides the common provider-allocation and descriptor-registration helpers used by the Pistachio clock-controller files.

## Important APIs/Data Structures
- `pistachio_clk_alloc_provider()` allocates `struct pistachio_clk_provider`, the backing clock array, and the provider MMIO mapping.
- `pistachio_clk_register_provider()` warns about failed slots and publishes the provider via `of_clk_add_provider()`.
- `pistachio_clk_register_gate()`, `pistachio_clk_register_mux()`, `pistachio_clk_register_div()`, and `pistachio_clk_register_fixed_factor()` iterate static descriptors and register each clock into the provider array.
- `pistachio_clk_force_enable()` prepares and enables selected clocks after provider setup.

## Control Flow
Higher-level init code first allocates a provider, then calls one or more of the registration helpers with static descriptor arrays, then publishes the provider and optionally force-enables critical outputs. The helpers themselves are intentionally thin loops over descriptor tables.

## Dependencies
Depends on OF mapping helpers, the common clock framework registration APIs, and the descriptor types declared in `clk.h`.

## Integration Points
This file is the shared substrate for all Pistachio clock providers registered in `clk-pistachio.c`, and its provider structure is also used by `clk-pll.c` when inserting PLL handles into the same arrays.

## Risks
Provider registration only warns on failed individual clocks and still publishes the provider, so downstream consumers can see sparse arrays with error slots. There is no cleanup path for partially registered providers because the code runs in early init and assumes the static topology is mostly correct.

## Test/Build Signals
A Pistachio build verifies the helper interfaces. Runtime validation should ensure failed slots are visible in boot logs and that force-enabled clocks either succeed or report explicit errors.
