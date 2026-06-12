# Research: sources/linux/drivers/net/ethernet/realtek/r8169_firmware.h

## Purpose

This header declares the r8169 firmware helper interface and the `struct rtl_fw` state used to request, parse, execute, and release Realtek firmware action streams.

## Important APIs/Data Structures

- `rtl_fw_write_t` and `rtl_fw_read_t` are callback types for register writes and reads against `struct rtl8169_private`.
- `RTL_VER_SIZE` fixes the stored firmware version buffer size.
- `struct rtl_fw` stores PHY and MAC MCU access callbacks, the loaded `struct firmware`, firmware name, device pointer, parsed version string, and `phy_action` action array metadata.
- Public helpers are `rtl_fw_request_firmware()`, `rtl_fw_release_firmware()`, and `rtl_fw_write_firmware()`.

## Control Flow

- There is no executable control flow in the header.
- Callers populate a `struct rtl_fw` with callbacks, firmware name, and device pointer, then request firmware, apply it, and release it.

## Dependencies

- Includes kernel device and firmware loader declarations.
- Forward-declares `struct rtl8169_private`, whose full definition is owned by the r8169 implementation.
- Implemented by `r8169_firmware.c`.

## Integration Points

- Consumed by r8169 main/PHY code to isolate firmware parsing and execution from hardware-specific callback implementations.
- The `struct device *dev` field ties firmware requests and warnings to the PCI device.
- The parsed `version` can be used by r8169 diagnostics or logs after request success.

## Risks

- Callers must initialize all required callbacks before applying firmware; null callbacks would fail at runtime.
- `phy_action.code` points into the loaded firmware blob, so it is invalid after `rtl_fw_release_firmware()`.
- Version size and action pointer types must match the parser implementation.

## Test/Build Signals

- Build signal: users of the firmware helper should compile with callback typedefs and prototypes in scope.
- Runtime signal: request/apply/release order should keep `phy_action.code` valid only while the firmware object is held.
- Link signal: `r8169_firmware.c` must be included in the `r8169` composite object so these prototypes resolve.
