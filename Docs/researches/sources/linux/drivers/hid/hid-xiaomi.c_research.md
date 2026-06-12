# Research: sources/linux/drivers/hid/hid-xiaomi.c

## Purpose
This file fixes the Xiaomi Mi Dual Mode Wireless Mouse Silent Edition descriptor so side buttons are advertised as normal mouse buttons. The original descriptor declares only three buttons, while the fixed descriptor exposes five.

## Important APIs/Data Structures
- `MI_SILENT_MOUSE_ORIG_RDESC_LENGTH` records the descriptor size expected from the affected mouse.
- `mi_silent_mouse_rdesc_fixed[]` is the replacement report descriptor with button usage maximum and count set to five.
- `xiaomi_report_fixup()` swaps the descriptor for `USB_DEVICE_ID_MI_SILENT_MOUSE` when the expected original length matches.
- `xiaomi_devices[]` binds the fixup to the Bluetooth Xiaomi mouse ID.

## Control Flow
When HID parses a matching Xiaomi mouse, the HID core calls the `.report_fixup` callback. The callback checks the product ID and descriptor length, logs that it is fixing the descriptor, replaces the descriptor pointer, and updates the size. No runtime event rewriting is needed; normal HID input parsing then maps five buttons.

## Dependencies
- Includes HID, module, init headers, and `hid-ids.h` for Xiaomi IDs.
- Depends on HID descriptor fixup running before input mapping.

## Integration Points
- Integrates with the generic HID mouse path by correcting the descriptor rather than implementing custom input handling.
- The replacement descriptor keeps report IDs, motion axes, wheel, and vendor feature report layout while extending the button block.

## Risks
- The fixup only applies when the descriptor length is exactly 87 bytes; devices with equivalent but length-changed firmware will not be fixed.
- A descriptor-compatible but semantically different product sharing the ID could receive the wrong button layout.

## Test/Build Signals
- Build signal: successful module build and device-table generation for the Bluetooth HID ID.
- Runtime signal: probe should log the descriptor fixup and userspace should see buttons 4 and 5 in addition to standard left/right/middle buttons.
