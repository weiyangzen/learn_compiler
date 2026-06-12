# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v4_20.h

## Purpose
QSERDES transmit and receive lane register offsets for signal conditioning, CDR, equalization, calibration, and status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `30` preprocessor register-offset macros with common prefix `QSERDES_V4_20`. Important families by name are RX RX (15); RX DFE (4); TX LANE (3); TX VMODE (1); TX PI (1); RX FO (1); RX UCDR (1); RX AUX (1). Representative offsets include `QSERDES_V4_20_TX_LANE_MODE_1` = `0x88`, `QSERDES_V4_20_TX_LANE_MODE_2` = `0x8c`, `QSERDES_V4_20_TX_LANE_MODE_3` = `0x90`, `QSERDES_V4_20_TX_VMODE_CTRL1` = `0xc4`, `QSERDES_V4_20_TX_PI_QEC_CTRL` = `0xe0`, `QSERDES_V4_20_RX_RX_MODE_RATE_0_1_B3` = `0x1d0`, `QSERDES_V4_20_RX_RX_MODE_RATE3_B4` = `0x1fc`, `QSERDES_V4_20_RX_PHPRE_CTRL` = `0x200`, `QSERDES_V4_20_RX_DFE_CTLE_POST_CAL_OFFSET` = `0x20c`, `QSERDES_V4_20_RX_MARG_COARSE_CTRL2` = `0x23c`. Numeric offsets span `0x8` through `0x23c`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_V4_20_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
