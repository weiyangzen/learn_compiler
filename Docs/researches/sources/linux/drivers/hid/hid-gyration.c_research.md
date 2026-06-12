# Research: sources/linux/drivers/hid/hid-gyration.c

## Purpose
`hid-gyration.c` handles special usages emitted by several Gyration remote devices. It maps vendor-page usages to meaningful Linux input keys and converts a specific Generic Desktop usage into an immediate press/release event.

## Important APIs/data structures
`gyration_input_mapping()` checks for `HID_UP_LOGIVENDOR` usages and maps selected usage IDs to keys such as `KEY_HOME`, `KEY_DVD`, `KEY_MEDIA`, color keys, and media-category keys. `gyration_event()` intercepts Generic Desktop usage `0x82`, emits a press and release through `input_event()`/`input_sync()`, and consumes the event.

## Control flow
There is no custom probe, so the HID core handles parsing and startup. During input mapping, recognized vendor usages are remapped and repeat support is enabled with `EV_REP`. At runtime, the event callback handles the special Generic Desktop usage only when the device has an input claim and a HID input target.

## Dependencies
The file depends on HID input mapping APIs, Linux input key codes, and `hid-ids.h` for Gyration vendor/product IDs.

## Integration points
The `gyration` HID driver matches three Gyration USB remote product IDs. It integrates entirely through HID input mapping and event callbacks.

## Risks
Only known vendor usage IDs are mapped; unknown usages fall through to default handling. The forced press/release event assumes `usage->type` and `usage->code` are meaningful for the Generic Desktop usage. Repeat is enabled for all mapped vendor usages.

## Test/build signals
Build is standard HID/input coverage. Runtime validation needs matching remotes and event inspection showing the expected key codes and repeat capability. Tests should include unmapped vendor usages, the Generic Desktop `0x82` usage, and behavior when the HID device is not claimed for input.
