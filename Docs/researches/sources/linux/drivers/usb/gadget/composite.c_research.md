# Research: sources/linux/drivers/usb/gadget/composite.c

## Purpose
`composite.c` is the central implementation of the Linux USB composite gadget framework. It lets one `usb_composite_driver` expose one USB device with multiple `usb_configuration` objects and multiple `usb_function` drivers, while owning EP0 setup dispatch, descriptor generation, string ID allocation, configuration switching, suspend/resume, disconnect/reset, and registration with the lower `usb_gadget_driver` layer.

## Important APIs and Data Structures
- Exports framework helpers used by function/config drivers: `config_ep_by_speed_and_alt()`, `config_ep_by_speed()`, `usb_add_function()`, `usb_remove_function()`, `usb_function_deactivate()`, `usb_function_activate()`, `usb_interface_id()`, `usb_func_wakeup()`, `usb_add_config_only()`, `usb_add_config()`, `usb_string_id()`, `usb_string_ids_tab()`, `usb_gstrings_attach()`, `usb_string_ids_n()`, `usb_composite_probe()`, `usb_composite_unregister()`, `usb_composite_setup_continue()`, and `usb_composite_overwrite_options()`.
- Core state is in `struct usb_composite_dev`, including the gadget pointer, device descriptor, active config, config list, EP0 requests, OS descriptor request, delayed-status count, string ID cursor, attached gadget-string containers, and synchronization fields.
- `struct usb_configuration` stores configuration descriptors, attributes, power, speed capability flags, functions list, interface-to-function lookup table, and optional setup/unbind callbacks.
- `struct usb_function` supplies per-function descriptors by speed, `bind`, `set_alt`, `setup`, `disable`, `suspend`, `resume`, `get_status`, `func_suspend`, endpoint bitmaps, OS descriptor tables, and string tables.
- Private helpers include `function_descriptors()`, `next_desc()`, `config_buf()`, `config_desc()`, `bos_desc()`, `device_qual()`, `reset_config()`, `set_config()`, and OS descriptor filling routines.

## Control Flow
- Driver registration enters through `usb_composite_probe()`, which copies `composite_driver_template` into the caller's composite driver and registers it with `usb_gadget_register_driver()`.
- Gadget binding runs `composite_bind()`: allocate `usb_composite_dev`, initialize lists and locks, prepare EP0 request state with `composite_dev_prepare()`, call the composite driver's `bind()`, optionally allocate the OS descriptor EP0 request, and finalize the device descriptor.
- Configuration construction happens during bind through `usb_add_config_only()`/`usb_add_config()` and `usb_add_function()`. Function `bind()` callbacks allocate interface IDs, string IDs, endpoints, and speed-specific descriptors. Failed config binding unwinds functions and removes the config.
- EP0 setup is handled by `composite_setup()`. It answers standard descriptor requests, set/get configuration, set/get interface, SuperSpeed function status and function suspend requests, Microsoft OS descriptors, WebUSB URL descriptors, and then delegates unmatched requests to matching function or configuration setup callbacks.
- `set_config()` validates the requested configuration, disables the old one, records endpoint ownership from descriptors, calls every function's `set_alt(..., 0)`, manages delayed status, sets self-powered/remote-wakeup state, and updates VBUS draw.
- Disconnect/reset call `reset_config()` and driver callbacks. Suspend/resume fan out to functions and composite callbacks while adjusting self-powered state and VBUS draw.
- Unbind removes all configurations/functions, calls driver unbind when requested, cleans EP0 requests and gadget strings, releases dynamic endpoints, frees default manufacturer text, and clears gadget driver data.

## Dependencies
- Uses USB gadget/composite public interfaces from `<linux/usb/gadget.h>`, `<linux/usb/composite.h>`, `<linux/usb/otg.h>`, and WebUSB helpers from `<linux/usb/webusb.h>`.
- Uses descriptor constants and packed USB layout from the USB chapter 9 headers, plus `u_os_desc.h` for Microsoft OS descriptor support.
- Depends on lower UDC `usb_gadget` operations for registration, endpoint queueing, activation/deactivation, VBUS draw, remote wakeup, function wakeup, speed capabilities, endpoint disposal, and optional BOS configuration parameters.
- Relies on function drivers to provide valid descriptor tables, endpoint choices, `set_alt()`/`disable()` callbacks, optional setup/status callbacks, and consistent OS descriptor metadata.

## Integration Points
- Called by legacy composite gadget drivers through `usb_composite_probe()` and by configfs through directly declared internal helpers such as `composite_dev_prepare()` and `composite_os_desc_req_prepare()`.
- Function drivers in `drivers/usb/gadget/function/` consume its exported APIs for interface IDs, string IDs, descriptor assignment, endpoint speed configuration, delayed status, and activation gating.
- Configfs-provided gadgets reuse the composite core setup/teardown paths but wrap callbacks to protect against concurrent unbind.
- Host-visible integration is EP0: this file synthesizes device/config/BOS/string/OS/WebUSB descriptors and routes class/vendor requests to functions.

## Risks
- Descriptor arrays are trusted heavily. Missing speed descriptors, bad endpoint descriptor ordering, or missing SuperSpeed companion descriptors can produce `-EIO`, stalled enumeration, or warnings.
- `function_descriptors()` deliberately returns NULL if no descriptor table exists; several callers expect function drivers to be correct.
- Delayed status requires all functions that returned `USB_GADGET_DELAYED_STATUS` to call `usb_composite_setup_continue()`, otherwise control transfers can remain pending.
- Static descriptor templates in function drivers are patched during bind; multi-instance function drivers must ensure per-instance copied descriptors before concurrent use.
- OS descriptor and WebUSB request handling is size-sensitive and must remain bounded by EP0 buffers.
- Locking crosses spinlocks and UDC operations; activation/deactivation deliberately drops the composite lock around gadget callbacks.

## Test/Build Signals
- Builds as the composite gadget infrastructure module/object and exports GPL symbols used by many gadget functions.
- Useful build coverage comes from enabling USB gadget composite support plus representative functions such as ACM, ECM, EEM, FunctionFS, mass storage, and configfs.
- Runtime signals include successful enumeration at full/high/super/super-plus speeds, correct `lsusb -v` descriptors, successful SET_CONFIGURATION/SET_INTERFACE, working string language table, WebUSB/OS descriptor requests when enabled, and clean suspend/resume/reset/disconnect behavior.
- Negative tests should cover invalid descriptor requests, missing function descriptors, duplicate config IDs, delayed status completion, unbinding while configured, and remote-wakeup capability clearing.
