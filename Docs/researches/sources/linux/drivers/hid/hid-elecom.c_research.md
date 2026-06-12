# Research: sources/linux/drivers/hid/hid-elecom.c

## Purpose
This driver applies descriptor quirks for ELECOM mice and trackballs whose HID descriptors expose the wrong number of buttons or a bogus horizontal wheel. It lets the generic HID input stack handle the devices after correcting the descriptor bytes.

## Important APIs/Data Structures
- `MOUSE_BUTTONS_MAX` defines the intended fixed eight-bit button field width.
- `mouse_button_fixup()` validates descriptor offsets, clamps the target button count, then patches report count, usage maximum, and padding bit count.
- `elecom_report_fixup()` selects per-product descriptor repairs and passes product-specific descriptor offsets to `mouse_button_fixup()`.
- `elecom_devices[]` lists USB and Bluetooth ELECOM devices that need these quirks.
- `elecom_driver` registers only an `id_table` and `report_fixup`; it does not implement custom input event handling.

## Control Flow
When a matched device is parsed, `elecom_report_fixup()` switches on `hdev->product`. For the BM084 Bluetooth mouse, it looks for a consumer usage page at fixed descriptor offsets and clears the bogus horizontal-wheel usage page byte. For EX-G, DEFT, HUGE, HUGE Plus, and related variants, it calls `mouse_button_fixup()` with the descriptor offsets used by that product family and the desired button count, either six or eight.

`mouse_button_fixup()` first checks that the descriptor is large enough and that the expected HID item tags are present at all requested offsets. If validation succeeds, it logs a fixup message, clamps `nbuttons`, patches the button report count and usage maximum to `nbuttons`, and sets padding to `8 - nbuttons`.

## Dependencies
- Linux HID core report-fixup callback and HID device matching for USB and Bluetooth transports.
- `hid-ids.h` for all ELECOM product IDs.
- Generic HID input parsing after descriptor mutation; no custom evdev reporting is done here.

## Integration Points
- Registers HID driver `elecom` for a set of ELECOM USB and Bluetooth mice/trackballs.
- Descriptor mutations occur before the HID parser creates input fields, so the corrected button count becomes normal evdev button capabilities.
- BM084 Bluetooth-specific fix prevents the generic parser from exposing a nonexistent horizontal wheel.

## Risks
- All descriptor patches depend on fixed byte offsets and expected tags; firmware revisions with shifted descriptors will silently skip the fix.
- `mouse_button_fixup()` cannot prove the semantic meaning of the offsets beyond tag checks, so applying a listed product ID to a new descriptor layout could patch the wrong bytes.
- Button count is capped at eight, matching the fixed padding model; devices with more usable buttons would need a new descriptor strategy.
- The Bluetooth and USB ID list must stay in sync with known hardware variants, otherwise affected devices fall back to broken generic behavior.

## Test/Build Signals
- Build should verify HID Bluetooth and USB device match macros compile for all IDs.
- Runtime validation should inspect evdev capabilities for six-button and eight-button variants and confirm all extra buttons generate events.
- BM084 validation should confirm no false horizontal wheel capability is exposed.
- Descriptor-level tests should compare patched bytes at the documented offsets for each product family.
