# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lt_phy_regs.h

## Purpose
Defines LT PHY register offsets, bitfields, latency constants, P2P message-bus status registers, and PLL internal register addresses.

## Important APIs and Data Structures
Defines timing constants such as `XE3PLPD_MSGBUS_TIMEOUT_FAST_US`, LT PHY VDR/config registers, TX lane controls, `LT_PHY_RATE_UPDATE`, `XE3PLPD_PORT_BUF_CTL5()`, P2M status macros, and PLL address constants with `PLL_REG_ADDR()`.

## Control Flow
The macros are consumed by `intel_lt_phy.c` when programming VDR registers, P2P writes, lane enable bits, MacCLK controls, and PLL parameter address tables.

## Dependencies
Requires display register helper macros such as `_MMIO`, `_PICK_EVEN_2RANGES`, `REG_BIT`, `REG_GENMASK`, and Xe LPDP port index helpers from included context.

## Integration Points
Feeds LT PHY enable/disable, HDMI state calculation, signal-level programming, and P2P transaction handling.

## Risks
Register address selection depends on port index and PLL type; wrong offsets can program another lane or PLL bank. Some macros use 8-bit bitfield helpers, so mixing them with 32-bit values must be done carefully.

## Test and Build Signals
Build LT PHY code and run hardware register programming tests across TC ports, lane ownership modes, and both PLL address banks.
