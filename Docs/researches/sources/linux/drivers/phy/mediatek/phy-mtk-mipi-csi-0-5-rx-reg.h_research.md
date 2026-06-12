# Research: sources/linux/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5-rx-reg.h

## Purpose
- Defines register offsets and bitfields for MediaTek MIPI CSI CD-PHY receiver v0.5.
- Documents shared CSI0/CSI1/CSI2 macro applicability and differences between CSI0 and CSI1-style lanes.

## Important APIs/Data Structures
- `MIPI_RX_ANA00_CSIXA`, `MIPI_RX_ANA18_CSIXA`, `MIPI_RX_ANA1C_CSIXA`, `MIPI_RX_ANA20_CSI0A`, `MIPI_RX_ANA24_CSIXA`, `MIPI_RX_ANA40_CSIXA`, `MIPI_RX_WRAPPER80_CSIXA`, and `MIPI_RX_ANAA8_CSIXA` define the register map used by the CSI driver.
- Bitfields cover C-PHY enable, bandgap control, D-PHY clock mode and selection, EQ current/bandwidth tuning, reserve fields, wrapper reset mode, and byte-clock inversion.

## Control Flow
- The header has no executable flow.
- It drives control flow in `phy-mtk-mipi-csi-0-5.c` by naming the fields touched during power-on and power-off.

## Dependencies
- Relies on Linux `BIT()` and `GENMASK()` macros through the including C file context.

## Integration Points
- Included by the MIPI CSI CD-PHY v0.5 driver.
- The `CSIXA` offsets are combined with a second-bank offset in the C file for CSIXB programming.

## Risks
- Incorrect offset or mask definitions would misconfigure receiver lanes or EQ tuning.
- Similar CSI0 and CSI1 naming can be confusing; the comments are important for correct field selection.

## Test/Build Signals
- Build signal is successful compilation of the CSI driver using these macros.
- Runtime validation is camera receiver bring-up with correct lane mapping and byte-clock behavior.
