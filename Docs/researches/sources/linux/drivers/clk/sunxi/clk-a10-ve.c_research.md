# Research: sources/linux/drivers/clk/sunxi/clk-a10-ve.c

## Purpose
This file implements the legacy A10 video-engine clock as a divider-plus-gate composite clock and publishes a matching single-reset controller on the same register block.

## Important APIs/Data Structures
- Register constants describe the enable bit, divider field, and reset bit.
- `struct ve_reset_data` stores the register pointer, lock, and embedded reset controller.
- `sunxi_ve_reset_assert()` and `deassert()` manipulate the reset bit under `ve_lock`.
- `sun4i_ve_clk_setup()` registers the composite clock and reset controller.

## Control Flow
- Early OF init maps the register, allocates divider and gate components, reads the output name and parent, and registers the composite clock with `CLK_SET_RATE_PARENT`.
- It then adds the clock provider and, if successful, allocates/registers the one-reset reset controller.
- Error paths unwind provider, clock, allocations, and mapping.

## Dependencies
- Linux clock-provider, MMIO, OF, reset-controller, slab, and spinlock helpers.

## Integration Points
- Matches `allwinner,sun4i-a10-ve-clk`.
- Provides both clock and reset services to the video engine using one DT node.

## Risks
- Reset semantics are custom to this block and exposed with `of_reset_n_cells = 0`, so consumers must use the exact expected binding shape.
- Like other early OF legacy drivers, success paths intentionally keep mappings/live allocations around for the system lifetime.

## Test/Build Signals
- Build signal is successful compilation with reset-controller support.
- Runtime signals are successful early clock provider registration and working reset control for VE consumers.
