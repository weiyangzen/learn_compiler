# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v3.h

## Purpose
Physical Coding Sublayer register offsets used to reset, power up, start, train, and monitor a QMP PHY instance. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `134` preprocessor register-offset macros with common prefix `QPHY_V3_PCS`. Important families by name are TXDEEMPH (12); TEST (7); TXMGN (6); LFPS (6); INSIG (6); POWER (5); FLL (5); FIXED (5). Representative offsets include `QPHY_V3_PCS_SW_RESET` = `0x000`, `QPHY_V3_PCS_POWER_DOWN_CONTROL` = `0x004`, `QPHY_V3_PCS_START_CONTROL` = `0x008`, `QPHY_V3_PCS_TXMGN_V0` = `0x00c`, `QPHY_V3_PCS_TXMGN_V1` = `0x010`, `QPHY_V3_PCS_CLK_DEBUG_BYPASS_CTRL` = `0x10c`, `QPHY_V3_PCS_COMMA_POS_STATUS` = `0x208`, `QPHY_V3_PCS_REFGEN_REQ_CONFIG1` = `0x20c`, `QPHY_V3_PCS_REFGEN_REQ_CONFIG2` = `0x210`, `QPHY_V3_PCS_REFGEN_REQ_CONFIG3` = `0x214`. Numeric offsets span `0x0` through `0x214`.

## Control Flow
Runtime code is expected to include this header, choose a version-specific initialization table, write reset and power-down controls, program timing/training registers, assert start control, then poll status or lock-detect related offsets. This header itself has no branches or functions; its control-flow impact comes from the ordering requirements of the hardware programming sequence that consumes these constants.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_PCS_V3_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. The large register surface increases review risk because adjacent names are similar and many offsets are sequential. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. PCS-specific signals include reset/start completion, lock-detect behavior, and protocol status registers reaching expected values.
