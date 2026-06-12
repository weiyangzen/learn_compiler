# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v6_n4.h

## Purpose
QSERDES transmit and receive lane register offsets for signal conditioning, CDR, equalization, calibration, and status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `53` preprocessor register-offset macros with common prefix `QSERDES_V6_N4`. Important families by name are RX MODE (14); RX UCDR (6); TX TX (4); RX RX (4); TX LANE (3); RX DFE (3); RX SIGDET (3); TX RES (2). Representative offsets include `QSERDES_V6_N4_TX_CLKBUF_ENABLE` = `0x08`, `QSERDES_V6_N4_TX_TX_EMP_POST1_LVL` = `0x0c`, `QSERDES_V6_N4_TX_TX_DRV_LVL` = `0x14`, `QSERDES_V6_N4_TX_RESET_TSYNC_EN` = `0x1c`, `QSERDES_V6_N4_TX_PRE_STALL_LDO_BOOST_EN` = `0x20`, `QSERDES_V6_N4_RX_VGA_CAL_MAN_VAL` = `0xe8`, `QSERDES_V6_N4_RX_MODE_RATE2_B5` = `0x2e8`, `QSERDES_V6_N4_RX_MODE_RATE2_B6` = `0x2ec`, `QSERDES_V6_N4_RX_RX_SUMMER_CAL_SPD_MODE` = `0x30c`, `QSERDES_V6_N4_RX_RX_BKUP_CTRL1` = `0x310`. Numeric offsets span `0x8` through `0x310`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_TXRX_V6_N4_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
