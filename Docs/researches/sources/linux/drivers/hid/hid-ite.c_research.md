# Research: sources/linux/drivers/hid/hid-ite.c

## Purpose
This driver handles selected ITE and ITE-based HID devices that need small descriptor or event fixes beyond the generic HID input mapping. Its main targets are ITE keyboard controllers, Acer/Synaptics keyboard docks with touchpad on/off reports, and the ITE8595 rfkill button behavior.

## Important APIs/Data Structures
- `QUIRK_TOUCHPAD_ON_OFF_REPORT` is stored in `hid_set_drvdata()` from `id->driver_data` and gates the Acer touchpad report fixes.
- `ite_report_fixup()` edits known report descriptor bytes so touchpad on/off reports are treated as relative-style button events rather than absolute inputs.
- `ite_input_mapping()` maps vendor page `0x0088` usages `0x78` and `0x79` to `KEY_F22` and `KEY_F23`, matching userspace expectations for touchpad on/off keys.
- `ite_event()` synthesizes a press and release for `HID_GD_RFKILL_BTN` when the device reports only a release-like zero value.
- `ite_probe()` stores quirk data, opens/parses the report descriptor through `hid_open_report()`, and starts hardware with `HID_CONNECT_DEFAULT`.
- `ite_devices[]` matches ITE, 258A, and Synaptics/Acer dock device IDs.

## Control Flow
On probe, the driver records per-device quirks from the match table, opens HID reports, and starts the HID hardware. During report parsing, `ite_report_fixup()` checks exact descriptor sizes and byte offsets for known Acer dock descriptors, then changes the affected input item byte to `HID_MAIN_ITEM_RELATIVE`.

When HID input is configured, `ite_input_mapping()` intercepts the touchpad vendor page only for devices with the touchpad quirk. The two known usages are mapped to function keys; other usages on that page are ignored. Runtime events normally flow through generic HID input, except `ite_event()` catches `HID_GD_RFKILL_BTN` and emits a complete `KEY_RFKILL` press/release sequence through the input device.

## Dependencies
- HID core driver registration, descriptor fixup, input mapping, event, report open, and hardware start APIs from `<linux/hid.h>`.
- Linux input key/event definitions from `<linux/input.h>`.
- Device IDs from `hid-ids.h`.
- Generic HID input processing in `hid-input.c` consumes the fixed descriptors and mapped usages.

## Integration Points
- The driver integrates through `struct hid_driver ite_driver` callbacks: `.probe`, `.report_fixup`, `.input_mapping`, and `.event`.
- Userspace sees touchpad toggles as `KEY_F22` and `KEY_F23`, preserving the convention expected by desktop input stacks.
- The rfkill workaround injects events into the input device associated with the HID field, so it depends on `HID_CLAIMED_INPUT` and `field->hidinput` being set.

## Risks
- Descriptor edits are exact-size and exact-offset based. Any firmware variant with shifted bytes will silently miss the fix, while an incorrect match would corrupt the descriptor.
- The touchpad vendor page logic ignores all other `0x0088` usages for quirked devices, which is intentional but could hide future controls on related hardware.
- The rfkill path assumes the ITE8595 report contains only the rfkill button and arrives on release; applying that behavior to other devices would produce false presses.
- `hid_get_drvdata()` stores `driver_data` through a pointer cast, so this file assumes quirk values fit in pointer-sized storage.

## Test/Build Signals
- Build success requires the referenced USB vendor/product IDs to exist in `hid-ids.h`.
- Probe success is visible through `hid_info()` descriptor-fix messages on the known Acer dock models.
- Functional tests should confirm touchpad toggles emit `KEY_F22`/`KEY_F23` and rfkill emits a press and release despite the hardware reporting value zero.
- Generic HID input registration after `hid_hw_start()` is the primary integration signal.
