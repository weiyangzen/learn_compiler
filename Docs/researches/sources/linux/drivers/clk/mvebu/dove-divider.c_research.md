# Research: sources/linux/drivers/clk/mvebu/dove-divider.c

## Purpose
- Implements the Dove core PLL divider block, exporting programmable AXI/GPU/VMETA/LCD clocks beneath a fixed 2 GHz core PLL.

## Important APIs/Data Structures
- `struct dove_clk` stores divider bit positions, optional divider lookup table, base register address, and lock.
- `dove_load_divider()` applies the documented divider-load handshake using `DIV_CTRL0`/`DIV_CTRL1`.
- `dove_calc_divider()`, `dove_recalc_rate()`, `dove_determine_rate()`, and `dove_set_clock()` provide the clock operations.

## Control Flow
- `dove_divider_clk_init()` maps the register block, calls `dove_divider_init()`, and installs a onecell provider.
- `dove_divider_init()` registers a fixed-rate `core-pll` root and then registers the four divider clocks using the static `dove_hw_clocks[]` descriptors.
- Rate changes compute a divider, encode it, and then call the hardware load sequence under a shared spinlock.

## Dependencies
- Uses OF MMIO mapping, delay helpers, and the common clock framework.

## Integration Points
- Called from `dove.c` when a `marvell,dove-divider-clock` node is present.
- Provides clocks that likely feed multimedia and bus blocks on Dove.

## Risks
- The fixed 2 GHz `core-pll` root is an assumption noted as undocumented.
- Unsupported divider requests return `-EINVAL`, especially for the AXI clock’s sparse lookup table.

## Test/Build Signals
- Build signal: early-init helper, not a platform driver.
- Runtime signal: debug logging traces divider/rate calculations when enabled.
