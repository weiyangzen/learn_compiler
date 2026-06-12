# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4_20.h

## Purpose

This header maps the PCIe PCS offsets for the QMP V4.20 layout. It is a compact variant focused on endpoint refclock drive, oscillator action, equalization, Gen3/Gen4 RX evaluation timing, Gen4 equalization, and lane-1 insignia controls.

## Important APIs/Data Structures

Macros include `QPHY_V4_20_PCS_PCIE_ENDPOINT_REFCLK_DRIVE`, `OSC_DTCT_ACTIONS`, `EQ_CONFIG1`, `G3_RXEQEVAL_TIME`, `G4_RXEQEVAL_TIME`, `G4_EQ_CONFIG2`, `G4_EQ_CONFIG5`, plus `QPHY_V4_20_PCS_LANE1_INSIG_SW_CTRL2` and `INSIG_MX_CTRL2`.

## Control Flow

No runtime logic is defined here. The listed PCIe driver places these offsets in init tables and applies them through the same table programming flow used for other PHY generations.

## Dependencies

The header is standalone. Its offsets depend on a consumer using the V4.20 PCS or PCS lane-1 base, not the older V4 base.

## Integration Points

`phy-qcom-qmp-pcie.c` includes this file for PCIe configurations whose layouts expose Gen4 timing and lane-1 insignia registers at V4.20-specific offsets. The lane-1 macros integrate with the driver's optional `pcs_lane1` mapping.

## Risks

This file intentionally differs from V4 and V5 despite similar register names. A table that uses V4.20 offsets with a V4 base can corrupt unrelated PCS fields. The lane-1 controls also require the correct `pcs_lane1` base, which may be derived differently in legacy and modern bindings.

## Test/Build Signals

Build signal is successful compilation of V4.20 PCIe init tables. Runtime signal is Gen3/Gen4 link training without PHY initialization timeout and, where lane-1 controls are used, correct behavior on dual-lane PHYs.
