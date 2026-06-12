# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v8.h

## Purpose
USB-specific PCS register offsets for QMP v8 autonomous-mode, LFPS, receiver-detect, and power-state handling. The file is intentionally narrow: it names register offsets for this hardware block/version and leaves values, sequencing, and policy to the C driver tables that include it.

## Important APIs/Data Structures
The API surface is `28` preprocessor register-offset macros with common prefix `QPHY_V8_PCS_USB`. Important families by name are USB (28). Representative offsets include `QPHY_V8_PCS_USB_POWER_STATE_CONFIG1` = `0x00`, `QPHY_V8_PCS_USB_AUTONOMOUS_MODE_STATUS` = `0x04`, `QPHY_V8_PCS_USB_AUTONOMOUS_MODE_CTRL` = `0x08`, `QPHY_V8_PCS_USB_AUTONOMOUS_MODE_CTRL2` = `0x0c`, `QPHY_V8_PCS_USB_LFPS_RXTERM_IRQ_SOURCE_STATUS` = `0x10`, `QPHY_V8_PCS_USB_RXEQTRAINING_WAIT_TIME_S2` = `0x38`, `QPHY_V8_PCS_USB_RXTERMINATION_DLY_SEL` = `0x60`, `QPHY_V8_PCS_USB_POWER_STATE_CONFIG2` = `0x64`, `QPHY_V8_PCS_USB_POWER_STATE_CONFIG3` = `0x68`, `QPHY_V8_PCS_USB_POWER_STATE_CONFIG4` = `0x6c`. Numeric offsets span `0x0` through `0x6c`.

## Control Flow
Runtime code is expected to include this header, choose a version-specific initialization table, write reset and power-down controls, program timing/training registers, assert start control, then poll status or lock-detect related offsets. This header itself has no branches or functions; its control-flow impact comes from the ordering requirements of the hardware programming sequence that consumes these constants.

## Dependencies
The only compile-time dependency is the C preprocessor include guard `QCOM_PHY_QMP_PCS_USB_V8_H_`. The constants are plain `#define` numeric offsets and do not depend on types, functions, structs, or other headers. Semantic dependencies are external hardware register layouts and the driver tables that interpret these byte offsets relative to mapped PHY sub-block bases.

## Integration Points
It integrates by being included from Qualcomm QMP PHY driver code and from per-SoC register initialization tables that pair these offsets with byte values. The USB-specific namespace keeps LFPS/autonomous-mode values separate from generic PCS offsets so mixed USB/PCIe PHY code can select the correct register block.

## Risks
Offset drift is the main risk: a value copied from a nearby hardware generation can compile cleanly while programming the wrong register. Status offsets must not be treated like write-only configuration registers by consumers. Mode-specific constants need to stay aligned with the rate/protocol tables that consume them.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the QMP PHY objects that include this header; there are no local unit tests because the file contains constants only. Meaningful validation requires hardware bring-up or targeted driver tests that exercise the relevant PHY protocol and confirm lock, link training, and status polling still work. PCS-specific signals include reset/start completion, lock-detect behavior, and protocol status registers reaching expected values.
