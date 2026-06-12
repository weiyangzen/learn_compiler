# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-lalb-v8.h

## Purpose
Large QSERDES v8 LALB lane block register map covering both transmit and receive lane analog/digital controls. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `630` preprocessor register-offset macros with common prefix `QSERDES_V8_LALB`. Important families by name are DIG (95); CDR (94); RX MODE (32); TX0 (28); TX1 (28); DFE (28); KVCO (26); KP (21). Representative offsets include `QSERDES_V8_LALB_BIST_MODE_LANENO` = `0x0`, `QSERDES_V8_LALB_BIST_INVERT` = `0x4`, `QSERDES_V8_LALB_PERL_LENGTH1` = `0x8`, `QSERDES_V8_LALB_PERL_LENGTH2` = `0xc`, `QSERDES_V8_LALB_BIST_PATTERN1` = `0x10`, `QSERDES_V8_LALB_RX_EQU_KEQ_DN_LSB` = `0x4ec`, `QSERDES_V8_LALB_DIG_BKUP_RO_V2_BUS23` = `0x9c8`, `QSERDES_V8_LALB_DIG_BKUP_RO_V2_BUS24` = `0x9cc`, `QSERDES_V8_LALB_DIG_BKUP_RO_V2_BUS25` = `0x9d0`, `QSERDES_V8_LALB_DIG_BKUP_RO_V2_BUS26` = `0x9d4`. Numeric offsets span `0x0` through `0x9d4`.

## Control Flow
Consumers use the offsets while filling TX and RX initialization tables: transmitter swing/de-emphasis and lane mode values are written before or alongside receiver CDR, equalizer, signal-detect, and calibration settings. There is no executable control flow here, but wrong offsets alter the side effects of those driver write sequences.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_V8_LALBH_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. The large register surface increases review risk because adjacent names are similar and many offsets are sequential. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Lane-level signals include signal detect, equalization/adaptation success, and stable link operation at the rates represented by the mode registers.
