# Research: sources/linux/drivers/hid/hid-cmedia.c

## Purpose

`hid-cmedia.c` supports C-Media CM6533 HID jack-detection controls and HS-100B mute-button descriptor correction. It is unusual for this group because one source file registers two HID drivers from custom module init and exit functions.

## Important APIs/Data Structures

- `hs100b_rdesc_fixed` replaces the HS-100B descriptor so one bit is exposed as an absolute microphone mute usage rather than an unassigned bit.
- `struct cmhid` stores the HID device, associated input device, and switch map for jack detection.
- `cmhid_raw_event()` parses 16-byte CM6533 raw events, matching known suffix and plug-in/plug-out prefixes.
- `cmhid_input_configured()` forces the input device into `EV_SW` mode and registers `SW_HEADPHONE_INSERT`.
- `cmhid_driver` handles CM6533 jack detection; `cmhid_hs100b_driver` handles HS-100B descriptor fixup.

## Control Flow

The module init registers `cmhid_driver` first, then registers `cmhid_hs100b_driver`; if the second registration fails, the first is unregistered. CM6533 probe allocates `struct cmhid`, forces hid-input creation and hiddev exposure, parses reports, and starts hardware. Input configuration stores the input device and exposes the headphone switch. Raw reports with the expected length and suffix are compared against known plug-in and plug-out byte patterns and emit `SW_HEADPHONE_INSERT` changes. Remove stops hardware and frees state. HS-100B report fixup replaces the descriptor only when the original size matches.

## Dependencies

The file depends on HID core, input switch events, module init/exit, memory allocation, device logging, and `hid-ids.h`. It uses `HID_QUIRK_HIDINPUT_FORCE` and `HID_CONNECT_HIDDEV_FORCE` to ensure the CM6533 exposes both input and hiddev interfaces.

## Integration Points

The CM6533 path integrates with Linux input as an `EV_SW` headphone-insert switch and with hiddev for userspace access. The HS-100B path integrates only through report descriptor replacement before generic HID input mapping. Both drivers publish HID device tables for autoload.

## Risks

CM6533 raw-event parsing is byte-pattern based and only recognizes one jack switch type. `cmhid_input_mapping()` returns `-1`, suppressing normal HID input mapping so the custom switch setup must remain correct. The HS-100B descriptor replacement is size-based and may miss or mis-handle firmware variants. Custom init/exit means registration order and cleanup must stay balanced.

## Test/Build Signals

Build should compile both HID driver registrations in this file. Runtime tests should verify both device tables autoload, CM6533 creates an `EV_SW/SW_HEADPHONE_INSERT` input device, plug-in and plug-out raw packets generate switch events, hiddev is forced for CM6533, HS-100B logs descriptor fixup for the expected descriptor size, and module exit unregisters both drivers.
