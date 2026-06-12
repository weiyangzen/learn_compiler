# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-ln-shrd-v6.h

## Purpose
Lane-shared QSERDES register offsets for controls that sit outside a single TX/RX lane but are not the common PLL block. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `22` preprocessor register-offset macros with common prefix `QSERDES_V6_LN_SHRD`. Important families by name are RX MARG (9); RX MODE (7); TX ADAPT (2); DIV2 (1); RX Q (1); DAC (1); RX SUMMER (1). Representative offsets include `QSERDES_V6_LN_SHRD_RXCLK_DIV2_CTRL` = `0xa0`, `QSERDES_V6_LN_SHRD_RX_Q_EN_RATES` = `0xb0`, `QSERDES_V6_LN_SHRD_DFE_DAC_ENABLE1` = `0xb4`, `QSERDES_V6_LN_SHRD_TX_ADAPT_POST_THRESH1` = `0xc4`, `QSERDES_V6_LN_SHRD_TX_ADAPT_POST_THRESH2` = `0xc8`, `QSERDES_V6_LN_SHRD_RX_MODE_RATE_0_1_B6` = `0xec`, `QSERDES_V6_LN_SHRD_RX_MARG_COARSE_THRESH4_RATE3` = `0x10c`, `QSERDES_V6_LN_SHRD_RX_MARG_COARSE_THRESH5_RATE3` = `0x114`, `QSERDES_V6_LN_SHRD_RX_MARG_COARSE_THRESH6_RATE3` = `0x11c`, `QSERDES_V6_LN_SHRD_RX_SUMMER_CAL_SPD_MODE` = `0x128`. Numeric offsets span `0xa0` through `0x128`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_LN_SHRD_V6_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
