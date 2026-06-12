# Research: sources/linux/drivers/hid/hid-razer.c

## Purpose
This driver enables and remaps macro keys on Razer BlackWidow keyboards. It turns vendor keyboard usages into Linux macro key codes and sends a feature report to enable macro-key reporting on the BlackWidow mouse-interface function.

## Important APIs/Data Structures
`macro_key_remapping` is a module parameter controlling whether keyboard usages are remapped. `blackwidow_init[]` is the 91-byte feature report sent by `razer_probe()`. `razer_input_mapping()` maps keyboard usages `0x68` through `0x6c` to `KEY_MACRO1` through `KEY_MACRO5` with `hid_map_usage_clear()`.

## Control Flow
Probe parses the HID descriptor first. If the device type is `HID_TYPE_USBMOUSE`, it duplicates the static initialization buffer, submits it using `hid_hw_raw_request()` as a feature `SET_REPORT`, logs an error on a short or failed transfer, frees the buffer, and starts HID hardware. Input mapping runs during HID input setup and only consumes matching keyboard-page usages when remapping is enabled.

## Dependencies
The driver uses HID input mapping, HID raw feature reports, allocation helpers, module parameters, USB/HID IDs, and input key-code definitions from HID and input headers.

## Integration Points
The `.input_mapping` hook changes generic HID input translation. The `.probe` hook performs device initialization before `hid_hw_start()`. Device matching is limited to BlackWidow, BlackWidow Classic, and BlackWidow Ultimate IDs.

## Risks
The init feature report is opaque and device-specific; applying it to an unexpected interface would risk bad device behavior, so the type check matters. Short transfers are logged but do not abort startup. Disabling `macro_key_remapping` leaves usages to generic HID handling.

## Test/Build Signals
Build validates key constants and HID raw request signatures. Runtime testing should confirm macro keys emit `KEY_MACRO*` events and that the initialization report is sent only on the intended interface.
