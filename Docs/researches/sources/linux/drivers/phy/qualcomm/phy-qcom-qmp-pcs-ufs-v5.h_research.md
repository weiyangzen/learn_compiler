# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v5.h

## Purpose

This header defines QMP V5 UFS PCS offsets. It is close to the V4 UFS map but includes V5-specific receive signal-detect and gear capability offsets.

## Important APIs/Data Structures

Macros cover PHY start, power-down, software reset, 20 microsecond core-clock timer steps, PLL control, TX amplitude, BIST fixed pattern control, TX/RX high-speed gear capabilities, debug bus clock select, receive Hibern8 timing, `RX_SIGDET_CTRL1/2`, PWM/HS gear bands, ready status, TX mid-termination, and multi-lane control.

## Control Flow

No control flow is present. UFS PHY code sequences these offsets externally.

## Dependencies

The header is self-contained and is not consumed by the listed PCIe driver. It depends on a UFS PHY consumer using a V5 PCS base.

## Integration Points

It integrates with V5 UFS PHY initialization and power management, especially paths that configure signal detection, HS gear capabilities, and multi-lane behavior.

## Risks

The register names are similar to V4, but using the wrong version can misconfigure receive signal-detect or capability registers. Such mistakes may surface only at higher gears or during low-power transitions.

## Test/Build Signals

Build signal is successful inclusion by UFS PHY code. Runtime signals are ready status, stable link startup, correct HS/PWM gear behavior, and reliable Hibern8 transitions.
