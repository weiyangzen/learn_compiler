# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-com-v3.h

## Purpose

This header defines the DP COM block register offsets used by QMP V3/V4-style combo PHY control logic. The constants describe common-mode selection, software reset, power-down, Type-C control, and reset override registers.

## Important APIs/Data Structures

- `QPHY_V3_DP_COM_PHY_MODE_CTRL` selects USB3, DP, or combined PHY mode.
- `QPHY_V3_DP_COM_SW_RESET` and `QPHY_V3_DP_COM_RESET_OVRD_CTRL` participate in software reset sequencing.
- `QPHY_V3_DP_COM_POWER_DOWN_CTRL` controls common block power-down state.
- `QPHY_V3_DP_COM_TYPEC_CTRL` carries Type-C orientation and polarity control bits in the combo driver.
- `QPHY_V3_DP_COM_SWI_CTRL` and `QPHY_V3_DP_COM_TYPEC_PWRDN_CTRL` name additional COM control offsets.

## Control Flow

- The header has no executable control flow; it contributes symbolic offsets.
- In the combo driver, common init writes these offsets while enabling the shared COM block, selecting mode, releasing resets, and applying Type-C orientation.

## Dependencies

- It depends only on inclusion from C files that know the COM MMIO base.
- Bit definitions such as `USB3_MODE`, `DP_MODE`, `SW_PORTSELECT_MUX`, and reset override bits live in the consuming source file.

## Integration Points

- `phy-qcom-qmp-combo.c` uses these constants in `qmp_combo_com_init()` and related reset/power helpers for all listed combo compatibles.
- The offsets are shared across multiple hardware revisions where the COM register window remains V3-compatible.

## Risks

- These are raw offsets; using them against a non-compatible COM layout would program unrelated registers.
- Because reset and Type-C mode selection share this namespace, a wrong offset can break both USB and DP paths.
- The header does not encode register width, access ordering, or field masks.

## Test/Build Signals

- Build signal is successful inclusion wherever QMP combo COM offsets are referenced.
- Runtime signal is common-block init completing and USB/DP PHY-ready polls succeeding after mode and reset override writes.
- Type-C orientation testing indirectly validates `QPHY_V3_DP_COM_TYPEC_CTRL` use.
