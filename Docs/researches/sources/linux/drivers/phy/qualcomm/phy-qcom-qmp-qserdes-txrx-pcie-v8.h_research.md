# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-pcie-v8.h

## Purpose
PCIe-specific QSERDES v8 transmit and receive register offsets for lane offsets, adaptation, EOM, margining, and calibration. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `60` preprocessor register-offset macros with common prefix `QSERDES_V8_PCIE`. Important families by name are RX RX (20); RX UCDR (9); TX TX (4); TX LANE (3); TX RES (2); TX SEL (2); TX EQ (2); RX VGA (2). Representative offsets include `QSERDES_V8_PCIE_TX_RES_CODE_LANE_OFFSET_TX` = `0x030`, `QSERDES_V8_PCIE_TX_RES_CODE_LANE_OFFSET_RX` = `0x034`, `QSERDES_V8_PCIE_TX_LANE_MODE_1` = `0x07c`, `QSERDES_V8_PCIE_TX_LANE_MODE_2` = `0x080`, `QSERDES_V8_PCIE_TX_LANE_MODE_3` = `0x084`, `QSERDES_V8_PCIE_RX_UCDR_PI_CTRL1` = `0x058`, `QSERDES_V8_PCIE_RX_AUXDATA_BIN_RATE4` = `0x10c`, `QSERDES_V8_PCIE_RX_VTHRESH_CAL_MAN_VAL_RATE3` = `0x198`, `QSERDES_V8_PCIE_RX_VTHRESH_CAL_MAN_VAL_RATE4` = `0x19c`, `QSERDES_V8_PCIE_RX_GM_CAL` = `0x1a0`. Numeric offsets span `0x30` through `0x320`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_PCIE_V8_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. The `QSERDES_V8_PCIE_` namespace marks these constants as PCIe-specific v8 lane controls.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
