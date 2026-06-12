# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dsi_pll_regs.h

## Purpose
`vlv_dsi_pll_regs.h` defines BXT/GLK DSI PLL and MIPI clock-divider MMIO registers. It is the register-level companion to `vlv_dsi_pll.c`.

## Important APIs/Data Structures
- GLK escape clock registers: `MIPIO_TXESC_CLK_DIV1`, `MIPIO_TXESC_CLK_DIV2`, and masks.
- BXT clock divider register: `BXT_MIPI_CLOCK_CTL` with per-port TX escape, RX upper/lower, and 8x/3 divider shifts/masks.
- PLL control register: `BXT_DSI_PLL_CTL` with PVD ratio, DSIA/DSIC 16x divider selections, ratio mask, ratio limits, and reference clock.
- PLL enable register: `BXT_DSI_PLL_ENABLE` with `BXT_DSI_PLL_DO_ENABLE` and `BXT_DSI_PLL_LOCKED`.

## Control Flow
There is no executable control flow. Macros encode offsets, masks, and field construction used by PLL compute/program/reset code.

## Dependencies
- Includes `vlv_dsi_regs.h` for `_MIPI_PORT()` and MMIO helper context.
- Relies on `_MMIO()` from the display register-definition chain.

## Integration Points
- Used directly by `vlv_dsi_pll.c`.
- Complements `vlv_dsi_regs.h`, which defines general DSI controller and port registers.

## Risks
- The per-port macros rely on DSI ports A and C; unexpected ports would map through `_MIPI_PORT()` semantics incorrectly.
- Divider fields are packed into shared registers, so masks must be kept synchronized with programming and reset code to avoid leaving stale bits.
- Ratio min/max constants are platform policy encoded in a register header and must track hardware documentation.

## Test/Build Signals
- Compile coverage comes from `vlv_dsi_pll.c`.
- Runtime validation is indirect through DSI PLL lock success, pclk readout, and absence of BXT invalid-divider warnings.
