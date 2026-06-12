# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v4.h

## Purpose

This header maps the QMP V4 PCS_MISC register block. The names show Type-C control and status registers, a general miscellaneous configuration register, and clamp control.

## Important APIs/Data Structures

The macros are `QPHY_V4_PCS_MISC_TYPEC_CTRL`, `TYPEC_PWRDN_CTRL`, `PCS_MISC_CONFIG1`, `CLAMP_ENABLE`, `TYPEC_STATUS`, and `PLACEHOLDER_STATUS`, covering offsets `0x00` through `0x14`. There are no structs, functions, or inline helpers.

## Control Flow

The file contains no executable logic. A protocol driver includes it when a V4 PHY exposes PCS_MISC Type-C or clamp controls and performs its own ordered MMIO operations.

## Dependencies

The header is independent of the PCIe driver in the listed set; `phy-qcom-qmp-pcie.c` includes V3 PCS_MISC and PCIe PCS headers, not this V4 PCS_MISC header. Consumers must supply the mapped PCS_MISC base and register accessors.

## Integration Points

This register map is meant for QMP V4 drivers that need Type-C orientation or power-down coordination in addition to main PCS programming. It can sit beside protocol-specific PCS maps such as PCIe or USB headers.

## Risks

Type-C and clamp controls are often involved in shared-lane and orientation-sensitive designs. Applying this V4 layout to a later PCS_MISC generation, or using it with the wrong base, can disturb Type-C state or leave clamps incorrectly asserted.

## Test/Build Signals

Build signal is successful inclusion where these macros are referenced. Runtime signals are correct Type-C status reporting, expected clamp behavior, and no regressions in PHY power-down or orientation switching in the consuming driver.
