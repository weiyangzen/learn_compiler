# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v8.h

## Purpose
QSERDES common-block register offsets for PLL, spread-spectrum clocking, VCO tuning, clock selection, and common status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `64` preprocessor register-offset macros with common prefix `QSERDES_V8_COM`. Important families by name are SSC (8); PLL (6); LOCK (6); DIV (6); VCO (6); DEC (4); BIN (4); CMN (4). Representative offsets include `QSERDES_V8_COM_SSC_STEP_SIZE1_MODE1` = `0x000`, `QSERDES_V8_COM_SSC_STEP_SIZE2_MODE1` = `0x004`, `QSERDES_V8_COM_SSC_STEP_SIZE3_MODE1` = `0x008`, `QSERDES_V8_COM_CP_CTRL_MODE1` = `0x010`, `QSERDES_V8_COM_PLL_RCTRL_MODE1` = `0x014`, `QSERDES_V8_COM_DIV_FRAC_START2_MODE0` = `0x094`, `QSERDES_V8_COM_AUTO_GAIN_ADJ_CTRL_3` = `0x1ac`, `QSERDES_V8_COM_ADDITIONAL_MISC` = `0x1b4`, `QSERDES_V8_COM_CMN_STATUS` = `0x2c8`, `QSERDES_V8_COM_C_READY_STATUS` = `0x2f0`. Numeric offsets span `0x0` through `0x2f0`.

## Control Flow
The consuming driver normally programs SSC, divider, charge-pump, VCO, and lock-comparator fields before enabling the common PLL/core clock path, then waits on common-ready or lock status. This file contributes constants only, so sequencing lives in the including C tables and PHY bring-up paths.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_COM_V8_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Common-block signals include PLL lock and common-ready status after the configured sequence.
