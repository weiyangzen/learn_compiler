# Research: sources/linux/include/linux/usb/gadget_configfs.h

## Purpose
Provides macros used by USB gadget configfs code to implement string attributes and per-language string groups.

## Important APIs/Data Structures
`GS_STRINGS_R`, `GS_STRINGS_W`, and `GS_STRINGS_RW` generate configfs show/store handlers around `usb_string_copy`. `USB_CONFIG_STRING_RW_OPS` generates item operations and item type declarations for a language entry. `USB_CONFIG_STRINGS_LANG` generates `make_group` and `drop_item` operations for language directories, including duplicate language and maximum-language checks.

## Control Flow
Configfs creates a language group by name. The generated make callback allocates the target string structure, parses the directory name with `check_user_usb_string`, initializes the config group, checks the parent string list for duplicate language IDs, enforces `MAX_USB_STRING_LANGS`, and links the new entry. Drop operations release the config item.

## Dependencies
Depends on configfs types and on symbols supplied by gadget configfs users: `to_<struct>()`, `struct_in##_attr_release`, `struct_in##_langid_attrs`, `check_user_usb_string`, `usb_string_copy`, `MAX_USB_STRING_LANGS`, and a parent structure with `strings_group` and `string_list`.

## Integration Points
Used by composite gadget configfs implementations that expose USB string descriptors as writable configfs attributes. It bridges user-created language directories to `usb_gadget_strings`-style storage.

## Risks
The macros assume exact member names and helper functions in the consuming source, so compile errors can be opaque. List mutation has to be protected by the surrounding configfs locking model. Store handlers replace strings based on raw user input and must rely on `usb_string_copy` validation.

## Test/Build Signals
Build signals are macro expansion success in gadget configfs users. Runtime signals include creating duplicate language directories, exceeding language limits, writing strings, reading strings back, and configfs teardown without leaks.
