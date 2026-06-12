# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v6.h

## Purpose

This header defines the reduced QMP V6 USB3 PCS offset set visible in this subset. It names the core power-state, autonomous-mode, LFPS clear/high-count, RXEQ DFE timing, and receiver-detect delay registers.

## Important APIs/Data Structures

The macros are `QPHY_V6_PCS_USB3_POWER_STATE_CONFIG1`, `AUTONOMOUS_MODE_CTRL`, `LFPS_RXTERM_IRQ_CLEAR`, `LFPS_DET_HIGH_COUNT_VAL`, `RXEQTRAINING_DFE_TIME_S2`, `RCVR_DTCT_DLY_U3_L`, and `RCVR_DTCT_DLY_U3_H`.

## Control Flow

There is no runtime flow. USB PHY code includes the header and decides the order and values for programming these offsets.

## Dependencies

The header is standalone and is not included by the listed PCIe driver. It requires a V6 USB3 PCS MMIO base in the consumer.

## Integration Points

It integrates with V6 USB3 PHY bring-up and low-power support, particularly autonomous mode, LFPS receiver termination interrupt clearing, and U3 receiver detection.

## Risks

This file exposes only a subset of USB3 PCS registers, so consumers should not treat it as a complete V6 map. The offsets are similar to V7 in this subset, but generation-specific behavior may still differ outside the listed definitions.

## Test/Build Signals

Build signal is successful macro resolution. Runtime signals are correct USB3 power-state behavior, LFPS handling, RXEQ training, and receiver detection on V6 hardware.
