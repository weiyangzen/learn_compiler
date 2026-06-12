# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5_20.h

## Purpose
QSERDES transmit and receive lane register offsets for signal conditioning, CDR, equalization, calibration, and status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `73` preprocessor register-offset macros with common prefix `QSERDES_V5_20`. Important families by name are RX RX (36); RX DFE (7); TX ADAPT (6); RX UCDR (4); TX LANE (3); RX VGA (3); RX SIGDET (3); TX RES (2). Representative offsets include `QSERDES_V5_20_TX_RES_CODE_LANE_OFFSET_TX` = `0x30`, `QSERDES_V5_20_TX_RES_CODE_LANE_OFFSET_RX` = `0x34`, `QSERDES_V5_20_TX_LANE_MODE_1` = `0x78`, `QSERDES_V5_20_TX_LANE_MODE_2` = `0x7c`, `QSERDES_V5_20_TX_LANE_MODE_3` = `0x80`, `QSERDES_V5_20_RX_SIGDET_DEGLITCH_CNTRL` = `0x12c`, `QSERDES_V5_20_RX_RX_MARG_COARSE_THRESH4_RATE3` = `0x210`, `QSERDES_V5_20_RX_RX_MARG_COARSE_THRESH5_RATE3` = `0x218`, `QSERDES_V5_20_RX_RX_MARG_COARSE_THRESH6_RATE3` = `0x220`, `QSERDES_V5_20_RX_Q_PI_INTRINSIC_BIAS_RATE32` = `0x238`. Numeric offsets span `0x8` through `0x238`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_V5_20_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
