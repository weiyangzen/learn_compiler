# Research: sources/linux/drivers/hid/hid-quirks.c

## Purpose
This file centralizes Linux HID quirk selection. It maps known vendor/product IDs to static quirk flags, records devices that should bind to a special HID driver, filters devices that should be ignored by generic HID or hid-mouse, and supports runtime quirk overrides supplied through module parameters.

## Important APIs/Data Structures
The main static tables are `hid_quirks[]`, `hid_have_special_driver[]`, `hid_ignore_list[]`, and `hid_mouse_ignore_list[]`, all using `struct hid_device_id` entries and `driver_data` for quirk flags. Dynamic quirks use `struct quirks_list_struct`, `dquirks_list`, and `dquirks_lock`. Exported APIs are `hid_ignore()`, `hid_quirks_init()`, `hid_quirks_exit()`, and `hid_lookup_quirk()`.

## Control Flow
Static lookup starts in `hid_lookup_quirk()`: hard-coded NCR and old Jabra exceptions are checked first, then the dynamic list is searched under `dquirks_lock`, and finally `hid_gets_squirk()` folds together ignore, ignore-mouse, special-driver, and generic quirk matches. Runtime initialization parses strings of the form `0xvendor:0xproduct:0xquirks`, constructs a temporary ID, and adds or replaces a dynamic entry. `hid_ignore()` separately checks special ignore cases and the static ignore lists.

## Dependencies
The file depends on HID core matching helpers (`hid_match_id()`, `hid_match_one_id()`), list and mutex primitives, `hid-ids.h`, and HID quirk constants from the kernel HID headers.

## Integration Points
HID bus and low-level drivers call these exported helpers during device discovery, matching, and module parameter setup. The special-driver table influences whether generic HID should defer to a vendor driver.

## Risks
Table ordering and ID accuracy are critical because broad entries can shadow or affect many devices. Dynamic quirks replace static lookup entirely for a matching device. Incorrect ignore or special-driver entries can make devices disappear from generic input handling.

## Test/Build Signals
Build signal is compile/link coverage of the exported symbols and all referenced IDs. Runtime validation requires probing affected devices or using module quirk parameters and checking resulting `hdev->quirks` behavior.
