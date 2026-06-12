# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v4.h

## Purpose

This header provides QMP V4 DisplayPort PHY offsets, expanding the DP PHY register namespace with AUX interrupt status and updated lane/VCO/status positions.

## Important APIs/Data Structures

- `QSERDES_V4_DP_PHY_AUX_INTERRUPT_MASK`, `CLEAR`, and `STATUS` name the AUX interrupt register group.
- `QSERDES_V4_DP_PHY_VCO_DIV` is the V4 VCO divider offset.
- `QSERDES_V4_DP_PHY_TX0_TX1_LANE_CTL` and `TX2_TX3_LANE_CTL` control DP lane groups.
- `QSERDES_V4_DP_PHY_SPARE0` names a spare/control offset.
- `QSERDES_V4_DP_PHY_STATUS` is used for DP PHY status polling.

## Control Flow

- The file is a pure register-definition header.
- V4 combo callbacks write these offsets during AUX setup and DP PHY configuration, then poll the status register during link enable.

## Dependencies

- Consumers must include the shared generic DP PHY definitions for common offsets and bit masks.
- The combo driver supplies base addresses, clock/link-rate values, and the actual write sequences.

## Integration Points

- `phy-qcom-qmp-combo.c` V4/V5/V6-style configuration paths reference these offsets directly for AUX mask and lane control.
- Several SoC configs reuse V4-style callbacks even when their SERDES/TX tables are newer.

## Risks

- This header mixes generation-specific offsets with callbacks that are reused across later generations; register-layout arrays must ensure `cfg->regs` points at the correct status and VCO offsets.
- Wrong AUX mask/status offsets can hide AUX errors or prevent DP AUX calibration from working.
- The header does not define field values for lane control or status bits.

## Test/Build Signals

- Build signal is successful inclusion by combo PHY code with no missing constants.
- Runtime validation is successful DP AUX operation, lane enable, and PHY status polling on V4-compatible hardware.
