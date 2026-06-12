# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v4.h

## Purpose

This header maps QMP V4 USB3 PCS registers. It covers power-state control, autonomous mode, LFPS interrupt and timing registers, RX equalization training timing, receiver detection delays, TX ones/zeros run length, ALFPS deglitch, signal-detect startup, and test control.

## Important APIs/Data Structures

The `QPHY_V4_PCS_USB3_*` macros span offsets `0x000` through `0x058`, including `POWER_STATE_CONFIG1`, `AUTONOMOUS_MODE_STATUS`, `AUTONOMOUS_MODE_CTRL/CTRL2`, LFPS status/clear/high-count/TX timing, RXEQ training lock/wait/CTLE/DFE times, receiver-detect delay low/high, ARCVR detect controls, `TXONESZEROS_RUN_LENGTH`, `ALFPS_DEGLITCH_VAL`, `SIGDET_STARTUP_TIMER_VAL`, and `TEST_CONTROL`.

## Control Flow

No executable control flow exists. USB PHY code uses these offsets during initialization, autonomous-mode setup, LFPS handling, and receiver-detection tuning.

## Dependencies

The header is standalone and is not used by the listed PCIe driver. It requires a USB3 PCS base mapped by a consumer.

## Integration Points

It integrates with QMP USB3 PHY drivers that manage SuperSpeed power states and LFPS/RXEQ behavior. The offset names match USB3-specific PCS behavior rather than PCIe or UFS PCS maps.

## Risks

USB3 LFPS and RXEQ timing are sensitive. Applying V4 offsets to V5/V6/V7 layouts can produce enumeration, resume, or receiver-detection failures without obvious compile-time symptoms.

## Test/Build Signals

Build signal is successful macro inclusion by USB PHY code. Runtime signals are stable SuperSpeed enumeration, LFPS wake behavior, receiver detection, RX equalization training, and autonomous mode transitions.
