# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v4.h

## Purpose

This header maps the QMP V4 UFS PCS register block. It includes start, power-down, reset, core-clock timing, PLL, TX amplitude, BIST, gear capability, debug, line configuration, Hibern8, signal-detect, gear band, ready status, mid-termination, and multi-lane controls.

## Important APIs/Data Structures

Key macros include `QPHY_V4_PCS_UFS_PHY_START`, `POWER_DOWN_CONTROL`, `SW_RESET`, `TIMER_20US_CORECLK_STEPS_MSB/LSB`, `PLL_CNTL`, TX amplitude levels, `BIST_FIXED_PAT_CTRL`, `TX_HSGEAR_CAPABILITY`, `RX_HSGEAR_CAPABILITY`, `DEBUG_BUS_CLKSEL`, `LINECFG_DISABLE`, `RX_MIN_HIBERN8_TIME`, `RX_SIGDET_CTRL2`, PWM/HS gear band registers, `READY_STATUS`, `TX_MID_TERM_CTRL1`, and `MULTI_LANE_CTRL1`.

## Control Flow

There is no executable flow. Consumers use the macros inside their own UFS PHY initialization, reset, and status-polling sequences.

## Dependencies

The header is standalone and not included by the listed PCIe driver. It requires a consumer with a V4 UFS PCS base.

## Integration Points

It integrates with UFS PHY drivers that need both basic PCS bring-up and higher-level UFS capability tuning such as HS gear support, BIST, and multi-lane setup.

## Risks

This is a larger map than V2/V3, so offset drift is a key risk. Gear capability and Hibern8 timing mistakes can cause failures after basic probe, especially during speed changes or suspend/resume.

## Test/Build Signals

Build signal is successful macro resolution in UFS code. Runtime signals are ready status, successful gear negotiation, stable Hibern8 behavior, and correct line configuration on V4 hardware.
