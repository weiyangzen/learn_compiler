# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v3.h

## Purpose

This header defines QMP V3 DisplayPort PHY register offsets. It covers AUX interrupt and BIST registers, VCO division, TX lane group control, a spare register, and PHY status.

## Important APIs/Data Structures

- `QSERDES_V3_DP_PHY_AUX_INTERRUPT_MASK` and `QSERDES_V3_DP_PHY_AUX_INTERRUPT_CLEAR` are used for AUX error interrupt setup/clear.
- `QSERDES_V3_DP_PHY_AUX_BIST_CFG` names the V3 AUX BIST register.
- `QSERDES_V3_DP_PHY_VCO_DIV` is the VCO divider offset used by link-rate clock programming.
- `QSERDES_V3_DP_PHY_TX0_TX1_LANE_CTL` and `QSERDES_V3_DP_PHY_TX2_TX3_LANE_CTL` configure lane groups.
- `QSERDES_V3_DP_PHY_STATUS` is the V3 readiness/status poll offset.

## Control Flow

- The header has no executable path.
- In the combo driver’s V3 callbacks, these offsets support AUX initialization, lane control writes, and status polling around DP PHY enable.

## Dependencies

- Consuming code must provide the DP PHY base address and field values.
- Shared DP register and bit definitions come from the generic DP PHY header and the source file using this header.

## Integration Points

- `phy-qcom-qmp-combo.c` uses V3-style DP behavior for compatibles such as SC7180, SDM845, and SM6350 configurations.
- The constants align with the V3 register layout entries used by `cfg->regs[QPHY_DP_PHY_VCO_DIV]` and `cfg->regs[QPHY_DP_PHY_STATUS]`.

## Risks

- V3 has slightly different offsets from V2 and V4; copying V3 constants into another generation can cause bad lane or status programming.
- The header has no compile-time linkage to any specific compatible, so misuse is only caught through hardware failure.
- Status semantics are not documented here; callers must poll the correct bits.

## Test/Build Signals

- Build signal is successful resolution of V3 DP constants in combo PHY code.
- Runtime signal is successful AUX init and DP link training on V3-generation combo PHYs, including ready/status polls.
