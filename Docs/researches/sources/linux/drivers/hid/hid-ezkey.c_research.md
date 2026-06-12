# Research: sources/linux/drivers/hid/hid-ezkey.c

## Purpose
This driver applies input mapping quirks for an EZKey/BTC 8193 keyboard with broken consumer-control scroll-wheel usages. It maps special consumer usages to mouse button and wheel events and corrects one inverted wheel usage in the event callback.

## Important APIs/Data Structures
- `ez_input_mapping()` handles consumer-page usages `0x230`, `0x231`, and `0x232`.
- `ez_map_rel()` and `ez_map_key()` are local wrappers around `hid_map_usage()` for relative and key events.
- `ez_event()` intercepts the temporary `REL_HWHEEL` mapping and emits an inverted `REL_WHEEL` event instead.
- `ez_devices[]` matches `USB_VENDOR_ID_EZKEY` / `USB_DEVICE_ID_BTC_8193`.

## Control Flow
When the HID input layer maps usages, `ez_input_mapping()` ignores non-consumer-page usages. It maps consumer usage `0x230` to `BTN_MOUSE`, usage `0x231` to `REL_WHEEL`, and usage `0x232` temporarily to `REL_HWHEEL`. Returning one tells the HID input layer the quirk supplied the mapping.

At runtime, `ez_event()` first verifies the HID device has an input claim, that the field has a HID input, and that the usage has a type. If the event is the temporary `REL_HWHEEL` mapping, it reports an inverted `REL_WHEEL` event to the input device and returns one to consume the original event. Other events pass through unchanged.

## Dependencies
- Linux HID core for mapping and event callbacks.
- Linux input core for `EV_REL`, `EV_KEY`, `REL_WHEEL`, `REL_HWHEEL`, `BTN_MOUSE`, and `input_event()`.
- `hid-ids.h` for EZKey/BTC IDs.

## Integration Points
- Registers HID driver `ezkey` for the BTC 8193 device.
- Integrates with generic HID input by overriding only selected consumer usages.
- Uses a temporary mapping to `REL_HWHEEL` as an internal marker so the event callback can invert and re-emit the value as vertical wheel movement.

## Risks
- The temporary `REL_HWHEEL` capability may appear in the input device capability bitmap even though runtime events are converted to `REL_WHEEL`.
- The inversion is hard-coded for usage `0x232`; other firmware layouts may need a different sign or mapping.
- Only the matched BTC 8193 ID receives the quirk, so related keyboards with the same broken usage design require ID additions.
- The event callback assumes the input device is available through `field->hidinput`.

## Test/Build Signals
- Build requires HID input mapping/event APIs and input constants.
- Runtime validation should verify consumer usage `0x230` generates `BTN_MOUSE`, `0x231` generates normal wheel movement, and `0x232` generates inverted vertical wheel events.
- Regression testing should confirm unrelated keyboard and consumer usages continue through generic HID mapping.
