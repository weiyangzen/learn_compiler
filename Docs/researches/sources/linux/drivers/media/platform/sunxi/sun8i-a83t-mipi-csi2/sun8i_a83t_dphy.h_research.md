# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_dphy.h

## Purpose
This header defines A83T D-PHY register offsets, bit fields, analog tuning macros, and the D-PHY registration prototype.

## Important APIs/Data Structures
Important macros cover D-PHY control, status, and analog register fields, including reset, shutdown, stop/ULPS status bits, external resistor enable, internal resistance, and sink strength. The exported API is `sun8i_a83t_dphy_register`.

## Control Flow
There is no executable control flow. The macros are consumed by D-PHY power management and by receiver initialization code that writes the D-PHY control init value.

## Dependencies
It includes `sun8i_a83t_mipi_csi2.h` for the device structure forward context used by the registration function.

## Integration Points
This header bridges the integrated PHY file and the CSI-2 receiver file. The receiver calls the registration function during resource setup.

## Risks
Magic init and analog constants are opaque hardware contract values. Incorrect bit definitions can prevent the receiver from leaving reset or recognizing lane stop state.

## Test/Build Signals
Compilation validates the registration prototype and macro syntax. Runtime signals are PHY provider registration and successful D-PHY power transitions during stream-on/off.
