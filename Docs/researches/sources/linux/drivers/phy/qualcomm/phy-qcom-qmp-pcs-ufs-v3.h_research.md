# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v3.h

## Purpose

This header defines QMP V3 UFS PCS offsets. It covers PHY start, power-down, transmit amplitude, receive resynchronization and Hibern8 timing, signal-detect controls, ready status, TX mid-termination, and multi-lane control.

## Important APIs/Data Structures

The exported macros are `QPHY_V3_PCS_UFS_PHY_START`, `POWER_DOWN_CONTROL`, `TX_LARGE_AMP_DRV_LVL`, `TX_SMALL_AMP_DRV_LVL`, `RX_SYM_RESYNC_CTRL`, `RX_MIN_HIBERN8_TIME`, `RX_SIGDET_CTRL1/2`, `READY_STATUS`, `TX_MID_TERM_CTRL1`, and `MULTI_LANE_CTRL1`.

## Control Flow

The header has no code path. A UFS PHY implementation supplies sequencing and MMIO operations around these offsets.

## Dependencies

It is self-contained and not directly used by the listed PCIe driver. It assumes consumers have mapped a V3 UFS PCS region.

## Integration Points

The macros integrate with UFS PHY startup and power-management code. The addition of multi-lane and mid-termination controls relative to smaller maps is important for higher-capability UFS designs.

## Risks

The V3 offsets differ from V2 and later V4/V5/V6 layouts. Incorrect generation selection can disturb signal-detect or multi-lane controls, producing intermittent link or power-state failures.

## Test/Build Signals

Build signal is successful inclusion by UFS PHY code. Runtime signals are ready-status behavior, reliable UFS link bring-up, Hibern8 stability, and correct behavior on multi-lane configurations.
