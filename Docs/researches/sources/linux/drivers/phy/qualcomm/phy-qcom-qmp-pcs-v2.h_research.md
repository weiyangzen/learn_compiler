# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v2.h

## Purpose
Physical Coding Sublayer register offsets used to reset, power up, start, train, and monitor a QMP PHY instance. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `32` preprocessor register-offset macros with common prefix `QPHY_V2_PCS`. Important families by name are FLL (5); POWER (4); LOCK (3); TXDEEMPH (2); RX (2); PLL (2); LFPS (2); L1SS (2). Representative offsets include `QPHY_V2_PCS_SW_RESET` = `0x000`, `QPHY_V2_PCS_POWER_DOWN_CONTROL` = `0x004`, `QPHY_V2_PCS_START_CONTROL` = `0x008`, `QPHY_V2_PCS_TXDEEMPH_M6DB_V0` = `0x024`, `QPHY_V2_PCS_TXDEEMPH_M3P5DB_V0` = `0x028`, `QPHY_V2_PCS_FLL_CNTRL1` = `0x0c0`, `QPHY_V2_PCS_RX_SIGDET_LVL` = `0x1d8`, `QPHY_V2_PCS_L1SS_WAKEUP_DLY_TIME_AUXCLK_LSB` = `0x1dc`, `QPHY_V2_PCS_L1SS_WAKEUP_DLY_TIME_AUXCLK_MSB` = `0x1e0`, `QPHY_V2_PCS_PCI_PCS_STATUS` = `0x174`. Numeric offsets span `0x0` through `0x1e0`.

## Control Flow
Runtime code is expected to include this header, choose a version-specific initialization table, write reset and power-down controls, program timing/training registers, assert start control, then poll status or lock-detect related offsets. This header itself has no branches or functions; its control-flow impact comes from the ordering requirements of the hardware programming sequence that consumes these constants.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_PCS_V2_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. PCS-specific signals include reset/start completion, lock-detect behavior, and protocol status registers reaching expected values.
