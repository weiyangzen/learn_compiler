# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_30.h

## Purpose

This header defines QMP V6.30 PCIe PCS offsets. It is similar in scope to V6.20 but shifts register positions for the V6.30 layout.

## Important APIs/Data Structures

Macros cover `POWER_STATE_CONFIG2`, `TX_RX_CONFIG`, `ENDPOINT_REFCLK_DRIVE`, `OSC_DTCT_ACTIONS`, `EQ_CONFIG1`, `G3_RXEQEVAL_TIME`, `G4_RXEQEVAL_TIME`, `G4_EQ_CONFIG5`, `G4_PRE_GAIN`, `RX_MARGINING_CONFIG1/3/5`, and `G3/G4_FOM_EQ_CONFIG5`.

## Control Flow

There is no runtime control flow. `phy-qcom-qmp-pcie.c` includes the header and applies these offsets through static init tables selected by compatible data.

## Dependencies

The header is self-contained and depends on a V6.30-compatible PCIe PCS base supplied by a consumer. The listed PCIe driver is the direct consumer.

## Integration Points

It supports PCIe PHY configs that use the V6.30 offset layout and require Gen3/Gen4 equalization, margining, and FOM configuration. The driver combines these offsets with V6.30 sub-block offsets in `struct qmp_pcie_offsets`.

## Risks

The register set resembles V6.20, but many offsets are shifted by `0x08` or more. Treating V6.30 as V6.20 can silently program the wrong registers. These settings affect high-speed equalization and margining, so errors may appear only under specific PCIe speeds or board conditions.

## Test/Build Signals

Build signal is successful table compilation. Runtime signal is successful PHY initialization and PCIe link training at the intended generation, especially where Gen4 equalization and margining values are used.
