# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_20.h

## Purpose

This header maps the QMP V6.20 PCIe PCS register layout. It names power-state, TX/RX config, endpoint refclock, oscillator action, equalization, Gen3/Gen4 timing, pre-gain, RX margining, and figure-of-merit equalization registers.

## Important APIs/Data Structures

The macros include `QPHY_PCIE_V6_20_PCS_POWER_STATE_CONFIG2`, `TX_RX_CONFIG`, `ENDPOINT_REFCLK_DRIVE`, `OSC_DTCT_ATCIONS`, `EQ_CONFIG1`, `G3_RXEQEVAL_TIME`, `G4_RXEQEVAL_TIME`, `EQ_CONFIG5`, `G4_PRE_GAIN`, `RX_MARGINING_CONFIG1/3/5`, and `G3/G4_FOM_EQ_CONFIG5`.

## Control Flow

No control flow is present. The listed PCIe driver includes this header and uses the offsets in table entries applied during PHY power-on initialization.

## Dependencies

The header is standalone and depends on the consumer to map a V6.20-compatible PCIe PCS base. It is directly consumed by `phy-qcom-qmp-pcie.c`.

## Integration Points

It integrates with newer PCIe PHY configs that need Gen4 equalization, RX margining, and FOM tuning. These offsets are used with the driver's per-compatible `qmp_phy_cfg_tbls`.

## Risks

The macro `QPHY_PCIE_V6_20_PCS_OSC_DTCT_ATCIONS` appears to preserve a misspelling in the symbol name. Consumers must use the exact name or the build will fail. More importantly, the V6.20 offsets should not be substituted for V6 or V6.30 because register positions change.

## Test/Build Signals

Build signal is successful compilation of tables using the exact macro names. Runtime signals include clean initialization polling, stable Gen4 link training, and expected RX margining behavior on V6.20-layout hardware.
