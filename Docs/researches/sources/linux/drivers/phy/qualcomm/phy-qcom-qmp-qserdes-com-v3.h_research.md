# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v3.h

## Purpose
QSERDES common-block register offsets for PLL, spread-spectrum clocking, VCO tuning, clock selection, and common status. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `99` preprocessor register-offset macros with common prefix `QSERDES_V3_COM`. Important families by name are VCO (14); CMN (9); PLL (8); LOCK (8); SSC (7); INTEGLOOP (7); DIV (6); DEBUG (5). Representative offsets include `QSERDES_V3_COM_ATB_SEL1` = `0x000`, `QSERDES_V3_COM_ATB_SEL2` = `0x004`, `QSERDES_V3_COM_FREQ_UPDATE` = `0x008`, `QSERDES_V3_COM_BG_TIMER` = `0x00c`, `QSERDES_V3_COM_SSC_EN_CENTER` = `0x010`, `QSERDES_V3_COM_DIV_FRAC_START1_MODE1` = `0x0c4`, `QSERDES_V3_COM_CMN_MISC1` = `0x17c`, `QSERDES_V3_COM_CMN_MISC2` = `0x180`, `QSERDES_V3_COM_CMN_MODE` = `0x184`, `QSERDES_V3_COM_CMN_VREG_SEL` = `0x188`. Numeric offsets span `0x0` through `0x188`.

## Control Flow
The consuming driver normally programs SSC, divider, charge-pump, VCO, and lock-comparator fields before enabling the common PLL/core clock path, then waits on common-ready or lock status. This file contributes constants only, so sequencing lives in the including C tables and PHY bring-up paths.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_QSERDES_COM_V3_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. Common-block signals include PLL lock and common-ready status after the configured sequence.
