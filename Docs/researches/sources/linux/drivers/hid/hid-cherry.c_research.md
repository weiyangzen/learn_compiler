# Research: sources/linux/drivers/hid/hid-cherry.c

## Purpose

`hid-cherry.c` supports Cherry Cymotion keyboards with special descriptor and key mapping needs. It fixes an invalid report descriptor range and maps three Cherry consumer usages to programmable keys.

## Important APIs/Data Structures

- `ch_report_fixup()` checks the descriptor for the known Cymotion pattern and changes two usage range bytes to `0xff 0x03`.
- `ch_input_mapping()` maps consumer usages `0x301`, `0x302`, and `0x303` to `KEY_PROG1`, `KEY_PROG2`, and `KEY_PROG3`.
- `ch_devices` matches Cherry Cymotion and Cymotion Solar product IDs.
- `ch_driver` provides the HID report-fixup and input-mapping callbacks.

## Control Flow

During HID report opening, the descriptor fixup patches the known bad bytes when the descriptor is large enough and matches the expected offsets. During hid-input setup, consumer-page usages are examined; the three known programmable-key usages are remapped and consumed, while other usages fall back to generic HID behavior.

## Dependencies

The file depends on HID core, module infrastructure, device logging, Linux input key definitions through HID mapping helpers, and `hid-ids.h`. It relies on the default HID probe/remove path because it defines no custom probe.

## Integration Points

The driver integrates through module autoload via `MODULE_DEVICE_TABLE`, HID report parsing via `report_fixup`, and input capability creation via `input_mapping`. After those fixes, normal hid-input and other HID core listeners handle the device.

## Risks

Descriptor patching uses fixed offsets and limited byte checks. A descriptor variation can either avoid the fix or be patched incorrectly. Only three special usages are mapped; unlisted keys remain generic or ignored. There is no device-specific runtime state, which reduces complexity but also means there is no fallback recovery if the descriptor fix is insufficient.

## Test/Build Signals

The file builds as a small HID module through `module_hid_driver(ch_driver)`. Runtime checks should verify the fixup log appears for known broken descriptors, Cherry programmable keys emit `KEY_PROG1` through `KEY_PROG3`, and normal keyboard behavior remains handled by hid-input.
