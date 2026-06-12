# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-ufs-v7.h

## Purpose
UFS-specific QSERDES transmit and receive register offsets tuned around UFS rates, mode tables, and DLL/fast-lock controls. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `57` preprocessor register-offset macros with common prefix `QSERDES_UFS_V7`. Important families by name are RX MODE (34); RX UCDR (9); TX RES (4); TX LANE (1); TX FR (1); RX TERM (1); RX VGA (1); RX EQU (1). Representative offsets include `QSERDES_UFS_V7_TX_RES_CODE_LANE_TX` = `0x28`, `QSERDES_UFS_V7_TX_RES_CODE_LANE_RX` = `0x2c`, `QSERDES_UFS_V7_TX_RES_CODE_LANE_OFFSET_TX` = `0x30`, `QSERDES_UFS_V7_TX_RES_CODE_LANE_OFFSET_RX` = `0x34`, `QSERDES_UFS_V7_TX_LANE_MODE_1` = `0x7c`, `QSERDES_UFS_V7_RX_MODE_RATE2_B3` = `0x248`, `QSERDES_UFS_V7_RX_MODE_RATE4_SB_B6` = `0x2c0`, `QSERDES_UFS_V7_RX_MODE_RATE4_SB_B7` = `0x2c4`, `QSERDES_UFS_V7_RX_DLL0_FTUNE_CTRL` = `0x348`, `QSERDES_UFS_V7_RX_SIGDET_CAL_TRIM` = `0x380`. Numeric offsets span `0x10` through `0x380`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_UFS_V7_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. The `QSERDES_UFS_` namespace marks these as UFS lane-tuning registers rather than generic PCIe/USB TX/RX maps.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
