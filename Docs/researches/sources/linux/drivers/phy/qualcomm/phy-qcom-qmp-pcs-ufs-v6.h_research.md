# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v6.h

## Purpose

This header maps QMP V6 UFS PCS registers. It extends older UFS maps with PCS control, UFS Gear 5 receive sync capability/wait timing, shifted debug and line configuration offsets, and S4-S7 TX post-emphasis levels.

## Important APIs/Data Structures

The macros include start, power-down, software reset, timer steps, `PCS_CTRL1`, PLL control, TX amplitude, BIST, TX/RX HS gear capability, `RX_HS_G5_SYNC_LENGTH_CAPABILITY`, debug bus, line configuration, Hibern8 and signal-detect controls, PWM/HS gear band, ready status, mid-termination, multi-lane control, `RX_HSG5_SYNC_WAIT_TIME`, and `TX_POST_EMP_LVL_S4` through `S7`.

## Control Flow

The header contains no executable logic. A UFS driver controls when these offsets are programmed and when readiness is polled.

## Dependencies

It is self-contained and not included by the listed PCIe driver. Correct use requires a V6 UFS PCS base and UFS-specific sequencing knowledge.

## Integration Points

It integrates with V6 UFS PHY drivers that support newer high-speed gear behavior and multi-lane control. The Gear 5 and post-emphasis macros are important for high-speed link tuning.

## Risks

V6 introduces new offsets and reorders some fields relative to V4/V5. Incorrect table generation can affect high-speed Gear 5 synchronization or post-emphasis, causing failures that may appear only under top-speed operation.

## Test/Build Signals

Build signal is successful UFS consumer compilation. Runtime signals are PCS ready status, successful Gear 5 negotiation where supported, stable Hibern8, and correct high-speed signal integrity with S4-S7 post-emphasis settings.
