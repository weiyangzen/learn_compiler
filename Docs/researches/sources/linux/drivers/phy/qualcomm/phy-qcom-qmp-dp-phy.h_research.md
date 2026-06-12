# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy.h

## Purpose

This header defines the common QMP DisplayPort PHY register offsets and field masks shared across version-specific DP PHY drivers. It covers revision/configuration registers, AUX configuration registers, common SERDES bias bits, TX swing/pre-emphasis mux bits, power-down control bits, and AUX error masks.

## Important APIs/Data Structures

- `QSERDES_DP_PHY_REVISION_ID0` through `REVISION_ID3` name revision registers.
- `QSERDES_DP_PHY_CFG`, `CFG_1`, `PD_CTL`, and `MODE` are central DP PHY control registers.
- `QSERDES_DP_PHY_AUX_CFG0` through `AUX_CFG9` define the AUX analog/digital tuning block.
- `QSERDES_V3_COM_BIAS_EN_*` constants define common bias/clock buffer bits used by AUX init.
- `DP_PHY_TXn_TX_DRV_LVL_*` and `DP_PHY_TXn_TX_EMP_POST1_LVL_*` define swing and pre-emphasis masks/mux enables.
- `DP_PHY_PD_CTL_*` and `PHY_AUX_*_ERR_MASK` define power-down and AUX error fields.

## Control Flow

- The header is declarative.
- Combo PHY callbacks write these offsets during AUX initialization, DP mode selection, link bring-up, power-down, and voltage/pre-emphasis updates.

## Dependencies

- Version-specific DP headers supply generation-specific offsets for status, VCO divider, lane control, and AUX interrupt registers.
- Consuming C files provide MMIO bases, polling logic, and concrete register values.

## Integration Points

- `phy-qcom-qmp-combo.c` uses this header throughout V3/V4/V8 AUX init and DP PHY configuration.
- DP PHY users indirectly rely on these definitions through generic PHY `.configure`, `.power_on`, `.calibrate`, and `.power_off` calls.
- The power-down bits coordinate AUX, PLL, lane, clamp, and PSR power states.

## Risks

- Many constants are raw field values rather than masks with helper macros; callers must combine them correctly.
- AUX tuning values are hardware-sensitive and are written as fixed magic numbers in consumers.
- Misuse of `DP_PHY_PD_CTL_*` bits can power down the wrong DP sub-block and produce hard-to-debug AUX or link failures.

## Test/Build Signals

- Build signal is successful inclusion by QMP DP/combo drivers.
- Runtime signal is successful AUX transactions, DP link training, voltage/pre-emphasis updates, and clean DP power-down.
- AUX calibration paths validate the AUX configuration offsets and error-mask behavior.
