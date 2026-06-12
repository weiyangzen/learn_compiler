# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v6_20.h

## Purpose
QSERDES transmit and receive lane register offsets for signal conditioning, CDR, equalization, calibration, and status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `40` preprocessor register-offset macros with common prefix `QSERDES_V6_20`. Important families by name are RX MODE (14); RX UCDR (5); RX DFE (4); TX LANE (3); TX RES (2); RX IVCM (2); TX TRAN (1); TX ADPT (1). Representative offsets include `QSERDES_V6_20_TX_RES_CODE_LANE_OFFSET_TX` = `0x30`, `QSERDES_V6_20_TX_RES_CODE_LANE_OFFSET_RX` = `0x34`, `QSERDES_V6_20_TX_TRAN_DRVR_EMP_EN` = `0xac`, `QSERDES_V6_20_TX_LANE_MODE_1` = `0x78`, `QSERDES_V6_20_TX_LANE_MODE_2` = `0x7c`, `QSERDES_V6_20_RX_EQU_ADAPTOR_CNTRL4` = `0x120`, `QSERDES_V6_20_RX_MODE_RATE3_B4` = `0x220`, `QSERDES_V6_20_RX_MODE_RATE3_B5` = `0x224`, `QSERDES_V6_20_RX_MODE_RATE3_B6` = `0x228`, `QSERDES_V6_20_RX_BKUP_CTRL1` = `0x22c`. Numeric offsets span `0x8` through `0x22c`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_PCIE_V6_20_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
