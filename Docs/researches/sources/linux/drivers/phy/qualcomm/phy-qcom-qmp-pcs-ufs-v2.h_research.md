# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v2.h

## Purpose

This header maps QMP V2 UFS PCS registers. It names start and power-down controls, transmit amplitude and post-emphasis levels, receiver timing and signal-detect controls, PWM gear band, and ready status.

## Important APIs/Data Structures

Macros include `QPHY_V2_PCS_UFS_PHY_START`, `POWER_DOWN_CONTROL`, TX large/small amplitude drive and post-emphasis levels, `RX_MIN_STALL_NOCONFIG_TIME_CAP`, `RX_SYM_RESYNC_CTRL`, `RX_MIN_HIBERN8_TIME`, `RX_SIGDET_CTRL2`, `RX_PWM_GEAR_BAND`, and `READY_STATUS`.

## Control Flow

No executable logic is present. A UFS PHY driver uses these offsets in its own init and power sequencing tables or direct MMIO writes.

## Dependencies

The header is self-contained and is not included by the listed PCIe driver. It depends on a UFS consumer mapping a V2 PCS base.

## Integration Points

The offsets integrate with QMP UFS drivers that configure link startup, Hibern8 timing, signal detection, and transmit amplitude for V2 PCS hardware.

## Risks

UFS timing and signal-detect registers are protocol-sensitive. Applying V2 offsets to V3 or later layouts can break link startup, Hibern8 transitions, or PWM/HS gear behavior while still compiling cleanly.

## Test/Build Signals

Build signal is successful macro inclusion by a UFS PHY consumer. Runtime signals are PCS ready status, successful UFS link startup, stable Hibern8 entry/exit, and expected gear negotiation.
