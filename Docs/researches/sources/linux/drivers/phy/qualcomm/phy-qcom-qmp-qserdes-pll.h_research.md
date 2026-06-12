# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-pll.h

## Purpose
Legacy/shared QSERDES PLL register offsets for programming clock synthesis and lock detection. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `58` preprocessor register-offset macros with common prefix `QSERDES_PLL`. Important families by name are SSC (9); VCO (7); DIV (6); PLL (5); LOCK (5); CLK (4); INTEGLOOP (4); BG (2). Representative offsets include `QSERDES_PLL_BG_TIMER` = `0x00c`, `QSERDES_PLL_SSC_EN_CENTER` = `0x010`, `QSERDES_PLL_SSC_ADJ_PER1` = `0x014`, `QSERDES_PLL_SSC_ADJ_PER2` = `0x018`, `QSERDES_PLL_SSC_PER1` = `0x01c`, `QSERDES_PLL_SYSCLK_EN_SEL` = `0x0a8`, `QSERDES_PLL_CORE_CLK_EN` = `0x184`, `QSERDES_PLL_CMN_CONFIG` = `0x18c`, `QSERDES_PLL_SVS_MODE_CLK_SEL` = `0x194`, `QSERDES_PLL_CORECLK_DIV_MODE1` = `0x1b4`. Numeric offsets span `0xc` through `0x1b4`.

## Control Flow
The consuming driver normally programs SSC, divider, charge-pump, VCO, and lock-comparator fields before enabling the common PLL/core clock path, then waits on common-ready or lock status. This file contributes constants only, so sequencing lives in the including C tables and PHY bring-up paths.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_PLL_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Common-block signals include PLL lock and common-ready status after the configured sequence.
