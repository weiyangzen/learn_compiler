# Research: sources/linux/drivers/clk/ux500/reset-prcc.c

## Purpose
This file implements a reset controller for U8500 PRCC blocks, exposing per-peripheral reset lines through the Linux reset framework.

## Important APIs/Data Structures
- `PRCC_RESET_LINE(prcc_num, bit)` flattens a `(PRCC, bit)` pair into one reset ID.
- `u8500_prcc_reset_*()` implement `reset`, `assert`, `deassert`, and `status` operations.
- `u8500_prcc_reset_xlate()` converts two-cell DT specifiers into flattened IDs.
- `u8500_prcc_reset_init()` maps PRCC blocks and registers a `reset_controller_dev`.

## Control Flow
- Setup code fills `phy_base[]` in `struct u8500_prcc_reset` and calls `u8500_prcc_reset_init()`.
- Init maps each available PRCC register block and registers the controller with `of_reset_n_cells = 2`.
- At runtime, operations derive the PRCC base from the ID, compute the bit index, and write active-low soft-reset set/clear registers.
- `reset()` performs assert, delay, deassert, delay; `status()` inverts the hardware bit because the reset line is active low.

## Dependencies
- Depends on the reset framework, MMIO helpers, DT reset translation, and the PRCC layout from `prcc.h`.

## Integration Points
- `u8500_of_clk.c` creates and seeds the controller, then hooks it to the `prcc-reset-controller` child DT node.
- Per-device DT consumers pass `<prcc-number bit>` reset specifiers.

## Risks
- The mapped base pointer returned by `u8500_prcc_reset_base()` is not checked by callers before `writel()`/`readl()`, relying on DT validation to avoid invalid IDs.
- There is no unmap or unregister path because this is early-init style setup.
- One-microsecond delays are vendor-derived constants; if hardware requirements differ on a new revision, resets may become marginal.

## Test/Build Signals
- Build success requires the reset framework and PRCC constants.
- Runtime signals are successful reset-controller registration and correct peripheral reset behavior from DT consumers.
