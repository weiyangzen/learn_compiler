# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v2.h

## Purpose

This header names QMP V2 DisplayPort PHY register offsets for AUX interrupt control, AUX BIST, VCO division, lane control, spare control, and PHY status.

## Important APIs/Data Structures

- `QSERDES_V2_DP_PHY_AUX_INTERRUPT_MASK` and `QSERDES_V2_DP_PHY_AUX_INTERRUPT_CLEAR` describe AUX interrupt handling offsets.
- `QSERDES_V2_DP_PHY_AUX_BIST_CFG` names the AUX BIST configuration register.
- `QSERDES_V2_DP_PHY_VCO_DIV` controls link-rate-related VCO division.
- `QSERDES_V2_DP_PHY_TX0_TX1_LANE_CTL` and `QSERDES_V2_DP_PHY_TX2_TX3_LANE_CTL` control DP lane groups.
- `QSERDES_V2_DP_PHY_STATUS` exposes PHY status polling bits.

## Control Flow

- The header is declarative and has no functions.
- Consumers choose offsets from this versioned namespace when building register-layout arrays or DP configuration code.

## Dependencies

- It depends on a consuming driver that supplies an MMIO base and field values.
- Shared DP bit definitions for power-down, AUX errors, and lane programming are outside this file.

## Integration Points

- This file is part of the QMP DP register-header family that lets combo or DP PHY drivers select the correct offsets per hardware generation.
- The constants mirror later V3/V4/V5/V6/V8 headers with generation-specific offset differences.

## Risks

- The initial comment uses `//` before a block comment, which is harmless in C99-style kernel C but stylistically inconsistent.
- V2 offsets differ from V3/V4; accidentally mixing them with another register layout would break AUX, VCO, or status handling.
- The header does not define masks, so callers must know the correct bit semantics.

## Test/Build Signals

- Build signal is successful preprocessing and use of the defined constants.
- Runtime signal in a consumer would be correct AUX handling, accepted link-rate VCO programming, and successful status polling on V2 DP PHY hardware.
