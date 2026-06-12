# Research: sources/linux/include/linux/soc/nxp/lpc32xx-misc.h

## Purpose
Exposes miscellaneous NXP LPC32xx SoC helpers for internal RAM mapping, Ethernet PHY interface selection, and loopback control.

## Important APIs/Data Structures
With `CONFIG_ARCH_LPC32XX`, APIs are `lpc32xx_return_iram()`, `lpc32xx_set_phy_interface_mode()`, and `lpc32xx_loopback_set()`. Disabled stubs return zero or do nothing.

## Control Flow
Consumers request IRAM mapping/DMA information, set PHY interface mode for Ethernet hardware, or toggle loopback state. The implementation performs SoC register work.

## Dependencies
Depends on Linux types, DMA/resource/MMIO annotations, and phylib `phy_interface_t`.

## Integration Points
LPC32xx Ethernet, memory, and board-support code use these helpers for SoC-global configuration.

## Risks
Disabled stubs returning zero can look like an empty IRAM region. Wrong PHY mode or loopback state can prevent Ethernet link or produce misleading diagnostics.

## Test/Build Signals
Build signals are LPC32xx and non-LPC32xx compilation. Runtime signals include valid IRAM data, Ethernet PHY mode matching board wiring, and loopback toggling only when requested.
