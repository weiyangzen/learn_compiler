# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v6.h

## Purpose

This header defines the QMP V6 DisplayPort PHY offsets for VCO division, AUX interrupt status, and PHY status.

## Important APIs/Data Structures

- `QSERDES_V6_DP_PHY_VCO_DIV` is the V6 link-rate VCO divider register.
- `QSERDES_V6_DP_PHY_AUX_INTERRUPT_STATUS` names the AUX interrupt status offset.
- `QSERDES_V6_DP_PHY_STATUS` names the PHY status polling offset.

## Control Flow

- The header is declarative only.
- The combo driver uses V6/V6-N4 register layouts and tables to drive clock setup and poll readiness against these offsets.

## Dependencies

- It depends on consumers for MMIO base selection and bit definitions.
- Shared DP power, AUX, and TX bit definitions live outside this version-specific header.

## Integration Points

- `phy-qcom-qmp-combo.c` uses V6 DP tables for SoCs such as SM8550, SM8650, SM8750, SAR2130P, and X1E80100-style configs.
- The V6 offsets feed the `QPHY_DP_PHY_VCO_DIV` and `QPHY_DP_PHY_STATUS` register-layout entries.

## Risks

- V6 and V8 both place some concepts similarly but not identically; relying on apparent similarity can lead to incorrect status or AUX handling.
- The small header does not define lane control offsets, so consumers must combine it with other generation-specific definitions where needed.

## Test/Build Signals

- Build signal is successful inclusion and use in V6-compatible QMP code.
- Runtime signal is accepted link-rate programming and successful DP PHY status polling on V6 hardware.
