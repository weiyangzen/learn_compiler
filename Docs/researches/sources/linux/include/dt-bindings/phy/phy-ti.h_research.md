# Research: sources/linux/include/dt-bindings/phy/phy-ti.h

## Purpose
Defines TI WIZ/SERDES clock-output indices.

## Important APIs/Data Structures
The constants identify WIZ mux clocks `TI_WIZ_PLL0_REFCLK`, `TI_WIZ_PLL1_REFCLK`, `TI_WIZ_REFCLK_DIG`, and the miscellaneous `TI_WIZ_PHY_EN_REFCLK` at index 16.

## Control Flow
DTS clock specifiers use these IDs; the TI SERDES/WIZ clock provider exposes or consumes the selected reference clock paths.

## Dependencies
Self-contained; depends on TI WIZ SERDES clock-index layout.

## Integration Points
Integrated by TI SERDES PHY nodes and consumers that need WIZ-provided reference clocks.

## Risks
The gap before index 16 is intentional for future additions. Code or DTS should not assume all clock indices are dense.

## Test/Build Signals
Signals include clock-provider registration, consumer lookup success, and stable SERDES link operation with the requested reference clock.
