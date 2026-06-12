# Research: sources/linux/include/linux/marvell_phy.h

## Purpose
Defines Marvell Ethernet PHY device IDs, page numbers, register offsets, and bit masks shared by PHY drivers and board-specific helpers.

## Important APIs/Data Structures
- `MARVELL_PHY_ID_*` constants identify supported Marvell PHY models.
- `MARVELL_PHY_FAMILY_ID()` masks model IDs to a family identifier.
- Page constants such as copper, fiber, LED, and VCT pages select register banks.
- Register and bit constants describe interrupt enable/status, cable diagnostics, LED control, wake-on-LAN, and MMD-related fields.

## Control Flow
PHY drivers match IDs, select the required page, read or write MDIO registers using these constants, and restore page state as needed. The header has no functions; flow is driven by PHY driver probe/configure/status paths.

## Dependencies
Relies on Linux integer and bit macros through include chains used by PHY drivers. It is normally consumed with `linux/phy.h` and MDIO helpers.

## Integration Points
Integrates Marvell-specific register programming with the generic PHY library, ethtool diagnostics, interrupt handling, LED configuration, and cable test support.

## Risks
Marvell PHYs use paged registers, so using an offset on the wrong page can alter unrelated hardware state. Device ID masks must remain aligned with actual model families. Wake, interrupt, and LED bits are hardware ABI and should not be reused for unsupported chips without validation.

## Test/Build Signals
Build coverage comes from Marvell PHY drivers. Runtime signals include PHY ID match, link negotiation, interrupt delivery, LED behavior, WoL configuration, cable diagnostics, and register access across page switches.
