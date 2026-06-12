# Research: sources/linux/drivers/clk/mmp/reset.c

## Purpose
- Implements an OF-backed reset controller for MMP clock blocks, mapping reset specifiers to per-clock reset cells and toggling reset bits in shared registers.

## Important APIs/Data Structures
- `struct mmp_clk_reset_unit` owns `reset_controller_dev` plus an array of `mmp_clk_reset_cell`.
- `mmp_of_reset_xlate()` resolves a DT reset argument by scanning cells for a matching `clk_id`.
- `mmp_clk_reset_assert()` and `mmp_clk_reset_deassert()` set or clear the configured bit mask under an optional spinlock.

## Control Flow
- `mmp_clk_reset_register()` allocates the reset unit, fills the controller fields, installs the custom xlate callback, and registers the controller.
- Consumers pass one-cell reset specifiers; translation returns the cell index, not the original clock ID.

## Dependencies
- Uses the Linux reset-controller framework, OF helpers, and local definitions from `reset.h`.

## Integration Points
- SoC clock init files generate reset cells from APBC/APBCP gate-clock descriptors and register them through this helper.

## Risks
- The implementation ignores `MMP_RESET_INVERT`; only straightforward assert=set/deassert=clear behavior is implemented here.
- `mmp_of_reset_xlate()` is linear in the number of reset cells, which is fine for small tables but still a design constraint.

## Test/Build Signals
- Build signal: compiled only when MMP reset support is linked; actual export is gated in `reset.h` by `CONFIG_RESET_CONTROLLER`.
- Runtime signal: invalid phandle arguments or unknown IDs return `-EINVAL`.
