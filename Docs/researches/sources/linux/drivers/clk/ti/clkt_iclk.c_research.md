# Research: sources/linux/drivers/clk/ti/clkt_iclk.c

## Purpose
This file implements interface-clock-specific idle control helpers for OMAP2/3 and provides a few `clk_hw_omap_ops` variants used by interface clocks with standard or specialized IDLEST handling.

## Important APIs/data structures
- `omap2_clkt_iclk_allow_idle()` and `omap2_clkt_iclk_deny_idle()`: manipulate the `CM_AUTOIDLE` companion of an interface clock’s `CM_ICLKEN` register.
- `omap2430_clk_i2chs_find_idlest()`: special-case IDLEST locator for OMAP2430 I2CHS.
- `clkhwops_iclk`, `clkhwops_iclk_wait`, `clkhwops_omap2430_i2chs_wait`: exported `clk_hw_omap_ops` variants.

## Control flow
Allow/deny idle both copy the clock’s `enable_reg`, flip the offset from `CM_ICLKEN` to `CM_AUTOIDLE` via XOR, read the register, and set or clear the same bit position. No registration happens here; other files attach these ops to clock instances.

For clocks that need readiness waiting, `clkhwops_iclk_wait` adds the default companion and IDLEST callbacks from `clkt_dflt.c`. OMAP2430 I2CHS instead supplies a custom `find_idlest` implementation because its IDLEST register lives in a different block than its enable bits.

## Dependencies
- `ti_clk_ll_ops` for MMIO access.
- `clkt_dflt.c` exported helpers for wait-capable ops.
- `clock.h` for `clk_hw_omap` structures and exported ops declarations.

## Integration points
- `interface.c` chooses among these ops based on DT compatible strings.
- Some gate-clock setup paths in `gate.c` also reuse interface wait ops for composite clocks.

## Risks
- The offset-XOR assumptions are layout-specific; reusing these helpers on mismatched hardware would write the wrong register.
- Only OMAP2430 I2CHS gets a custom IDLEST locator here; other exceptional modules must be handled elsewhere.

## Test/build signals
- Build signal: this file exports only helper symbols and ops tables, with no standalone registration path.
- Runtime signal: interface clocks using `clkhwops_iclk_wait` should idle/unidle through `CM_AUTOIDLE`.
- Runtime signal: OMAP2430 I2CHS readiness depends on the custom IDLEST mapping here.
