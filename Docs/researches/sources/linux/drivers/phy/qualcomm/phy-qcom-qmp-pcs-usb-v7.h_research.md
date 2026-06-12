# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v7.h

## Purpose

This header defines the QMP V7 USB3 PCS offsets present in this subset. It names the power-state, autonomous-mode, LFPS clear/high-count, RXEQ DFE timing, and receiver-detect delay registers.

## Important APIs/Data Structures

The exported macros are `QPHY_V7_PCS_USB3_POWER_STATE_CONFIG1`, `AUTONOMOUS_MODE_CTRL`, `LFPS_RXTERM_IRQ_CLEAR`, `LFPS_DET_HIGH_COUNT_VAL`, `RXEQTRAINING_DFE_TIME_S2`, `RCVR_DTCT_DLY_U3_L`, and `RCVR_DTCT_DLY_U3_H`.

## Control Flow

There is no executable control flow. A USB PHY consumer supplies ordering, values, and MMIO access.

## Dependencies

The header is self-contained and is not consumed by the listed PCIe driver. Correct use requires a V7 USB3 PCS base.

## Integration Points

The map integrates with QMP V7 USB3 PHY code for SuperSpeed power-state control, autonomous low-power behavior, LFPS handling, RX equalization timing, and receiver detection.

## Risks

The V7 subset mirrors the V6 offsets shown here, which can tempt consumers to share tables without validating hardware behavior. The macro prefix is the only compile-time guard against accidentally using the wrong generation.

## Test/Build Signals

Build signal is successful inclusion by USB PHY code. Runtime signals are reliable USB3 enumeration, U3 receiver detection, LFPS wake behavior, and stable autonomous-mode transitions on V7 hardware.
