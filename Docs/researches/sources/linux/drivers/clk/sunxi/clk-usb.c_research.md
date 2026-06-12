# Research: sources/linux/drivers/clk/sunxi/clk-usb.c

## Purpose
Provides a reusable Sunxi USB clock-gate and reset-controller implementation across several SoC variants. Each compatible supplies bitmasks describing which register bits are gate clocks and which are reset lines.

## Important APIs/data structures
- `struct usb_clk_data`: SoC-specific `clk_mask`, `reset_mask`, and `reset_needs_clk`.
- `struct usb_reset_data`: runtime reset-controller state including optional parent clock handle.
- `sunxi_usb_clk_setup()`: common setup helper.
- Reset ops:
  - `sunxi_usb_reset_assert()`
  - `sunxi_usb_reset_deassert()`

## Control flow
Each `CLK_OF_DECLARE` wrapper passes SoC-specific masks and a spinlock into `sunxi_usb_clk_setup()`. That helper maps the register block, gets the parent clock name, sizes a sparse onecell array from the highest set gate bit, and registers one gate clock per set bit. If a reset mask exists, it allocates `usb_reset_data`, optionally grabs the parent clock for reset-safe access, configures the reset controller, and registers it. Reset callbacks optionally enable the parent clock, clear or set the reset bit, and then disable the parent clock again.

## Dependencies
- OF-only clock declaration.
- CCF gate clocks.
- Linux reset-controller framework.
- Variant-specific shared spinlocks.

## Integration points
- Supports multiple compatibles, including `sun4i-a10`, `sun5i-a13`, `sun6i-a31`, `sun8i-a23`, `sun8i-h3`, and `sun9i-a80` USB clock nodes.
- Presents both clocks and resets from a single DT node.
- `reset_needs_clk` captures the A80 requirement that register access is clock-dependent.

## Risks
- Sparse-array sizing and `clk_num = i` semantics depend on bit iteration details; consumers must use hardware bit indices, not dense ordinal indices.
- Provider and reset registration failures do not unwind previously registered clocks.
- The code casts addresses of `u32` masks to `unsigned long *` for bit helpers, which is safe only because the masks are limited to 32 bits on supported builds.

## Test/build signals
- Built solely through `CLK_OF_DECLARE` hooks.
- Runtime success means visible USB clocks plus usable reset lines for controller/PHY bring-up.
- No explicit tests; USB host/device initialization is the effective integration signal.
