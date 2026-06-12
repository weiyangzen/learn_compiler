# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5_20.h

## Purpose

This header maps the QMP V5.20 PCIe PCS layout. It extends the compact PCIe PCS map with Gen3/Gen4 RX evaluation timing, Gen4 equalization, pre-gain, RX margining, and lane-1 insignia controls.

## Important APIs/Data Structures

Important macros include `QPHY_V5_20_PCS_PCIE_POWER_STATE_CONFIG2`, `ENDPOINT_REFCLK_DRIVE`, `OSC_DTCT_MODE2_CONFIG5`, `OSC_DTCT_ACTIONS`, `EQ_CONFIG1`, `PRESET_P10_POST`, `QPHY_PCIE_V5_20_PCS_G3_RXEQEVAL_TIME`, `QPHY_PCIE_V5_20_PCS_G4_RXEQEVAL_TIME`, `G4_EQ_CONFIG2`, `G4_EQ_CONFIG5`, `G4_PRE_GAIN`, `RX_MARGINING_CONFIG3`, and lane-1 insignia controls.

## Control Flow

The header has no code flow. The listed PCIe driver includes it and uses its offsets in static initialization tables that are applied by `qmp_pcie_init_registers()`.

## Dependencies

It is self-contained but requires a V5.20 PCS base and, for the lane-1 macros, a valid PCS_LANE1 base. It is directly consumed by `phy-qcom-qmp-pcie.c`.

## Integration Points

The macros support PCIe Gen4-capable QMP configurations, especially those needing RX margining and Gen4 equalization tuning. They integrate with the driver's `pcs_misc` and `pcs_lane1` table fields.

## Risks

There is a naming inconsistency: some RX evaluation macros use `QPHY_PCIE_V5_20_PCS_*` rather than `QPHY_V5_20_PCS_PCIE_*`. That is harmless to C but easy to miss in table maintenance. Offset mismatch can specifically harm Gen4 equalization and margining behavior.

## Test/Build Signals

Build signal is successful compilation of tables referencing both naming styles. Runtime signal is successful Gen3 and Gen4 training, valid RX margining behavior where exercised, and no PCS initialization timeout.
