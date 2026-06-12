# Research: sources/linux/drivers/usb/gadget/configfs.h

## Purpose
`configfs.h` is the local header that shares small configfs gadget helpers with USB function code. It declares the exported configfs unregister and OS descriptor directory setup helpers and provides a conversion helper from configfs items to `struct usb_os_desc`.

## Important APIs and Data Structures
- `unregister_gadget_item(struct config_item *item)` unregisters a configfs-created gadget from its UDC.
- `usb_os_desc_prepare_interf_dir()` creates the `os_desc` configfs directory for a function's interfaces and binds `struct usb_os_desc` objects to named interface subgroups.
- `to_usb_os_desc()` converts a `config_item` for an OS descriptor interface group into the containing `struct usb_os_desc`.
- The header relies on `struct config_group`, `struct config_item`, `struct usb_os_desc`, and `struct module`.

## Control Flow
- This file has no runtime control flow beyond the inline `to_usb_os_desc()` helper.
- Function drivers or helpers include it to call into `configfs.c` when creating OS descriptor configfs groups.

## Dependencies
- Includes `<linux/configfs.h>`.
- Depends on `struct usb_os_desc` being visible to includers through the surrounding USB gadget headers or source files.
- Implementations live in `configfs.c`; callers must link with the configfs gadget support object.

## Integration Points
- The header connects USB function-specific configfs code to the gadget configfs core.
- `usb_os_desc_prepare_interf_dir()` is used for Microsoft OS descriptor integration so function interfaces can expose compatible IDs and extended properties.
- `unregister_gadget_item()` allows configfs users or helpers to force a gadget unbind before structural changes.

## Risks
- `to_usb_os_desc()` assumes the passed item is a config group embedded in `struct usb_os_desc`; misuse with another configfs item type will produce invalid container pointers.
- The header exposes only declarations, so incorrect include ordering around `struct usb_os_desc` definitions can cause compile issues.

## Test/Build Signals
- Compile coverage comes from `CONFIG_USB_CONFIGFS` and function drivers using OS descriptor support.
- Runtime validation should verify OS descriptor configfs directories appear under function instances and that removing/unregistering gadgets through configfs does not leave stale UDC bindings.
