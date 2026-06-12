# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-dp-com-v8.h

## Purpose
DisplayPort-flavored QSERDES v8 common-block offsets for PLL, SSC, VCO, clock-forwarding, and common readiness. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `41` preprocessor register-offset macros with common prefix `DP_QSERDES_V8_COM`. Important families by name are SSC (6); VCO (4); PLL (3); LOCK (3); DIV (3); CLK (3); BIN (2); INTEGLOOP (2). Representative offsets include `DP_QSERDES_V8_COM_HSCLK_SEL_1` = `0x03c`, `DP_QSERDES_V8_COM_BIN_VCOCAL_CMP_CODE1_MODE0` = `0x058`, `DP_QSERDES_V8_COM_BIN_VCOCAL_CMP_CODE2_MODE0` = `0x05c`, `DP_QSERDES_V8_COM_SSC_STEP_SIZE1_MODE0` = `0x060`, `DP_QSERDES_V8_COM_SSC_STEP_SIZE2_MODE0` = `0x064`, `DP_QSERDES_V8_COM_SSC_EN_CENTER` = `0x0c0`, `DP_QSERDES_V8_COM_SVS_MODE_CLK_SEL` = `0x180`, `DP_QSERDES_V8_COM_CLK_FWD_CONFIG_1` = `0x2f4`, `DP_QSERDES_V8_COM_CMN_STATUS` = `0x314`, `DP_QSERDES_V8_COM_C_READY_STATUS` = `0x33c`. Numeric offsets span `0x3c` through `0x33c`.

## Control Flow
The consuming driver normally programs SSC, divider, charge-pump, VCO, and lock-comparator fields before enabling the common PLL/core clock path, then waits on common-ready or lock status. This file contributes constants only, so sequencing lives in the including C tables and PHY bring-up paths.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_DP_COM_V8_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. The `DP_QSERDES_V8_COM_` prefix distinguishes DisplayPort common registers from generic v8 QSERDES common offsets.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Common-block signals include PLL lock and common-ready status after the configured sequence.
