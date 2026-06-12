# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5_5nm.h

## Purpose
QSERDES transmit and receive lane register offsets for signal conditioning, CDR, equalization, calibration, and status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `315` preprocessor register-offset macros with common prefix `QSERDES_V5_5NM`. Important families by name are RX RX (92); RX UCDR (50); RX DFE (19); TX BIST (13); RX IDAC (10); RX AC (8); RX DCC (8); TX TX (7). Representative offsets include `QSERDES_V5_5NM_TX_BIST_MODE_LANENO` = `0x00`, `QSERDES_V5_5NM_TX_BIST_INVERT` = `0x04`, `QSERDES_V5_5NM_TX_CLKBUF_ENABLE` = `0x08`, `QSERDES_V5_5NM_TX_TX_EMP_POST1_LVL` = `0x0c`, `QSERDES_V5_5NM_TX_TX_IDLE_LVL_LARGE_AMP` = `0x10`, `QSERDES_V5_5NM_RX_TX_ADPT_CTRL` = `0x174`, `QSERDES_V5_5NM_RX_RX_MARG_COARSE_TUNE_STATUS` = `0x3dc`, `QSERDES_V5_5NM_RX_RX_BKUP_READ_BUS1_STATUS` = `0x3e0`, `QSERDES_V5_5NM_RX_RX_BKUP_READ_BUS2_STATUS` = `0x3e4`, `QSERDES_V5_5NM_RX_RX_BKUP_READ_BUS3_STATUS` = `0x3e8`. Numeric offsets span `0x0` through `0x3e8`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_V5_5NM_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. The large register surface increases review risk because adjacent names are similar and many offsets are sequential. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
