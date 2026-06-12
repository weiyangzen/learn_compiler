# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v8.h

## Purpose

This header maps the QMP V8 PCIe PCS register layout. It includes base PCIe power/refclock/equalization offsets plus newer high-speed tuning, RX margining, signal-detect, electrical-idle, power-state, and TX/RX configuration registers.

## Important APIs/Data Structures

Macros include `QPHY_PCIE_V8_PCS_POWER_STATE_CONFIG2`, `TX_RX_CONFIG`, `ENDPOINT_REFCLK_DRIVE`, `OSC_DTCT_ACTIONS`, `EQ_CONFIG1`, `G3/G4_RXEQEVAL_TIME`, `G4_EQ_CONFIG5`, `G4_PRE_GAIN`, `G12S1_TXDEEMPH_M6DB`, `G3S2_PRE_GAIN`, `RX_MARGINING_CONFIG1/3/5`, `RX_SIGDET_LVL`, `G3/G4_FOM_EQ_CONFIG5`, `ELECIDLE_DLY_SEL`, `POWER_STATE_CONFIG6`, `PCS_TX_RX_CONFIG1/2`, `EQ_CONFIG4`, and `EQ_CONFIG5`.

## Control Flow

The header contains no executable logic. The listed PCIe driver includes it and uses the macros in V8 SoC-specific init tables that are written during PHY power-on.

## Dependencies

The file is self-contained, but correct use requires a V8 PCIe PCS base and the QMP table-write helpers in the consuming driver.

## Integration Points

This is a direct dependency of `phy-qcom-qmp-pcie.c` for V8 PCIe PHY configurations such as the listed V8-generation tables. It provides the offsets needed for high-speed PCIe tuning beyond the older V4/V5/V6 maps.

## Risks

V8 adds many adjacent tuning registers, so table errors can be subtle. Signal-detect, electrical-idle, and margining settings can produce failures that look like link-training instability rather than a simple probe error. Formatting in this header is less aligned than older maps, so review should focus on values, not whitespace.

## Test/Build Signals

Build signal is successful compilation of V8 PCIe init tables. Runtime signals are PHY initialization completion, reliable PCIe link training, correct Gen3/Gen4 equalization behavior, and no unexpected signal-detect or electrical-idle failures.
