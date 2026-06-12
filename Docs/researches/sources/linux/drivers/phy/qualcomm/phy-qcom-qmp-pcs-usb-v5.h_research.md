# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v5.h

## Purpose

This header maps QMP V5 USB3 PCS registers. It is similar to V4 but adds LFPS configuration and RX termination delay selection while shifting several timing offsets.

## Important APIs/Data Structures

Macros include V5 USB3 power-state and autonomous-mode registers, LFPS source/clear/high-count/TX timing and `LFPS_CONFIG1`, RXEQ training lock/wait/CTLE/DFE timing, receiver-detect delays, ARCVR detect controls, `TXONESZEROS_RUN_LENGTH`, `ALFPS_DEGLITCH_VAL`, `SIGDET_STARTUP_TIMER_VAL`, `TEST_CONTROL`, and `RXTERMINATION_DLY_SEL`.

## Control Flow

The header has no executable logic. A USB PHY driver provides sequencing around these offsets.

## Dependencies

It is self-contained and not included by the listed PCIe driver. It depends on a consumer mapping a V5 USB3 PCS base.

## Integration Points

The map integrates with USB3 PHY initialization, LFPS configuration, receiver detection, RX equalization training, and autonomous low-power behavior on V5 QMP hardware.

## Risks

The V5 map looks close to V4 but includes shifted RXEQ and receiver-detect offsets. Copying V4 table values onto V5 offsets, or vice versa, can break SuperSpeed training or low-power wake.

## Test/Build Signals

Build signal is successful USB consumer compilation. Runtime signals are reliable USB3 enumeration, LFPS wake/clear behavior, RX termination timing, and stable autonomous-mode transitions.
