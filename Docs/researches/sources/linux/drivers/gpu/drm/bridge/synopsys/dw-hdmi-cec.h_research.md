# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.h

## Purpose
`dw-hdmi-cec.h` defines the private interface between the DW-HDMI parent bridge and the classic DW-HDMI CEC companion platform driver.

## Important APIs/Data Structures
- Forward declaration `struct dw_hdmi`.
- `struct dw_hdmi_cec_ops` provides parent-backed `write`, `read`, `enable`, and `disable` callbacks for CEC register access and block power/control.
- `struct dw_hdmi_cec_data` packages the parent HDMI pointer, ops table, and IRQ number for the child platform device.

## Control Flow
There is no runtime control flow in the header. The parent driver fills the data structure, and `dw-hdmi-cec.c` invokes the callbacks during adapter enable, transmit, receive, suspend, and resume paths.

## Dependencies
The header relies on Linux integer types such as `u8` being available in including translation units and avoids including the full DW-HDMI core by forward declaration.

## Integration Points
The CEC platform driver consumes this header directly. The parent DW-HDMI core must provide register access and enable/disable semantics that match the CEC block's clock/reset requirements.

## Risks
Callback contracts are not self-validating. A missing or mismatched ops table would lead to runtime failures in the CEC driver, and the IRQ must correspond to the CEC interrupt source exposed by the parent integration.

## Test/Build Signals
Build signals are successful compilation of the CEC module and parent code using the same structure definitions. Runtime validation is visible through CEC adapter probe and functional CEC transmit/receive paths.
