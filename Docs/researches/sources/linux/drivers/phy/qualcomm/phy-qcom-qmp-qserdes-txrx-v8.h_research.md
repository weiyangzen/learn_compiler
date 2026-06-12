# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v8.h

## Purpose
QSERDES transmit and receive lane register offsets for signal conditioning, CDR, equalization, calibration, and status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `57` preprocessor register-offset macros with common prefix `QSERDES_V8`. Important families by name are RX RX (16); RX UCDR (12); TX LANE (5); RX SIGDET (5); TX RES (4); TX TX (3); RX VGA (2); RX DFE (2). Representative offsets include `QSERDES_V8_TX_TX_EMP_POST1_LVL` = `0x00c`, `QSERDES_V8_TX_TX_DRV_LVL` = `0x014`, `QSERDES_V8_TX_RES_CODE_LANE_TX` = `0x034`, `QSERDES_V8_TX_RES_CODE_LANE_RX` = `0x038`, `QSERDES_V8_TX_RES_CODE_LANE_OFFSET_TX` = `0x03c`, `QSERDES_V8_RX_AUX_DATA_TCOARSE_TFINE` = `0x060`, `QSERDES_V8_RX_DCC_CTRL1` = `0x1a8`, `QSERDES_V8_RX_VTH_CODE` = `0x1b0`, `QSERDES_V8_RX_SIGDET_CAL_CTRL1` = `0x1e4`, `QSERDES_V8_RX_SIGDET_CAL_TRIM` = `0x1f8`. Numeric offsets span `0x8` through `0x1f8`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_V8_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
