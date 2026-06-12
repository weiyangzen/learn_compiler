# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6_20.h

## Purpose
Physical Coding Sublayer register offsets used to reset, power up, start, train, and monitor a QMP PHY instance. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `8` preprocessor register-offset macros with common prefix `QPHY_V6_20_PCS`. Important families by name are TX (2); EQ (2); G12S1 (1); G3S2 (1); RX (1); COM (1). Representative offsets include `QPHY_V6_20_PCS_G12S1_TXDEEMPH_M6DB` = `0x170`, `QPHY_V6_20_PCS_G3S2_PRE_GAIN` = `0x178`, `QPHY_V6_20_PCS_RX_SIGDET_LVL` = `0x190`, `QPHY_V6_20_PCS_COM_ELECIDLE_DLY_SEL` = `0x1b8`, `QPHY_V6_20_PCS_TX_RX_CONFIG1` = `0x1dc`, `QPHY_V6_20_PCS_TX_RX_CONFIG2` = `0x1e0`, `QPHY_V6_20_PCS_EQ_CONFIG4` = `0x1f8`, `QPHY_V6_20_PCS_EQ_CONFIG5` = `0x1fc`. Numeric offsets span `0x170` through `0x1fc`.

## Control Flow
Runtime code is expected to include this header, choose a version-specific initialization table, write reset and power-down controls, program timing/training registers, assert start control, then poll status or lock-detect related offsets. This header itself has no branches or functions; its control-flow impact comes from the ordering requirements of the hardware programming sequence that consumes these constants.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_PCS_V6_20_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. Versioned macro prefixes let multiple QMP hardware generations coexist without offset-name collisions.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. PCS-specific signals include reset/start completion, lock-detect behavior, and protocol status registers reaching expected values.
