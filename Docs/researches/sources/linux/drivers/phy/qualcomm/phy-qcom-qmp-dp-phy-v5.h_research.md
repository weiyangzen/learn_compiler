# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v5.h

## Purpose

This compact header defines the QMP V5 DisplayPort PHY offsets that differ from the generic and V4 headers: VCO divider, AUX interrupt status, and PHY status.

## Important APIs/Data Structures

- `QSERDES_V5_DP_PHY_VCO_DIV` identifies the V5 VCO divider register.
- `QSERDES_V5_DP_PHY_AUX_INTERRUPT_STATUS` identifies the V5 AUX interrupt status register.
- `QSERDES_V5_DP_PHY_STATUS` identifies the V5 PHY status register.

## Control Flow

- There is no control flow in this header.
- A consuming driver selects these offsets through a register layout or direct references when configuring V5 DP PHY hardware.

## Dependencies

- Common DP PHY offsets and bit definitions are supplied by other headers and the consuming source.
- The combo driver’s DP clock and status code must pair these offsets with the right compatible configuration.

## Integration Points

- V5 offsets are used by combo PHY configurations that share V4-style DP logic but need V5 status/VCO locations.
- These constants support link-rate clock setup and readiness polling.

## Risks

- The file only defines a small delta; consumers must not assume it is a complete DP PHY register map.
- A mismatched VCO divider offset would produce incorrect DP link or pixel clock behavior.
- A mismatched status offset can convert hardware failures into timeouts.

## Test/Build Signals

- Build signal is successful constant resolution in any V5-capable QMP driver.
- Runtime signal is clean DP link training at supported link rates and no status-poll timeouts on V5 hardware.
