# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-sgmii.h

## Purpose

This header defines PCS offsets for QMP SGMII PHY usage. It covers start, power-down, reset, line reset timing, transmit amplitude levels, ready status, mid-termination controls, and an SGMII miscellaneous control register.

## Important APIs/Data Structures

The macros include `QPHY_PCS_PHY_START`, `QPHY_PCS_POWER_DOWN_CONTROL`, `QPHY_PCS_SW_RESET`, `QPHY_PCS_LINE_RESET_TIME`, transmit large/small amplitude drive levels, `QPHY_PCS_PCS_READY_STATUS`, `QPHY_PCS_TX_MID_TERM_CTRL1/2`, and `QPHY_PCS_SGMII_MISC_CTRL8`.

## Control Flow

There is no control flow in the file. An SGMII PHY driver includes it and sequences start, reset, power-down, and tuning writes through MMIO accessors.

## Dependencies

The header is standalone and is not included by the listed PCIe driver. Correct use depends on a consumer mapping the SGMII PCS register block.

## Integration Points

It integrates with QMP SGMII PHY initialization and status polling code, providing names for both control and ready-status offsets. The generic names lack a generation suffix, so the consumer must ensure the hardware layout matches this SGMII map.

## Risks

The start and reset offsets are low in the block and easy to confuse with other QMP PCS layouts. Transmit amplitude and termination settings can affect signal integrity without causing obvious software failures.

## Test/Build Signals

Build signal is successful inclusion by an SGMII consumer. Runtime signals are PCS ready status assertion, correct line reset timing, and stable SGMII link operation after amplitude and termination programming.
