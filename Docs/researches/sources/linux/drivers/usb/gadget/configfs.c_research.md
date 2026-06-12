# Research: sources/linux/drivers/usb/gadget/configfs.c

## Purpose
`configfs.c` implements the configfs frontend for constructing USB gadgets from userspace. It exposes `/sys/kernel/config/usb_gadget` objects for gadget descriptors, strings, configurations, functions, Microsoft OS descriptors, and WebUSB settings, then bridges the created configfs model into the composite gadget framework when a UDC name is written.

## Important APIs and Data Structures
- `struct gadget_info` is the root configfs gadget object. It owns config groups, locks, device strings, available function instances, `usb_composite_driver`, embedded `usb_composite_dev`, OS descriptor fields, WebUSB fields, and unbind state.
- `struct config_usb_cfg` wraps one configfs configuration and contains its `usb_configuration`, string list, pending function list, and config string tables.
- `struct gadget_language` and `struct gadget_config_name` hold gadget-wide and per-configuration string data.
- Root attributes expose device descriptor fields, `UDC`, and `max_speed`; config attributes expose `MaxPower` and `bmAttributes`.
- Function instance creation is handled by `function_make()` via `usb_get_function_instance()`, and symlinking a function into a config calls `config_usb_cfg_link()`.
- Exported helpers are `usb_os_desc_prepare_interf_dir()` for function OS descriptor configfs directories and `unregister_gadget_item()` for external unregistration.

## Control Flow
- Module init registers a `configfs_subsystem` named `usb_gadget`; `gadgets_make()` creates each gadget root with default `functions`, `configs`, `strings`, `os_desc`, and `webusb` groups.
- Userspace writes descriptor attributes and creates language/config/function directories. Function names must be `FUNC.INSTANCE`; config names must contain `.bConfigurationValue`.
- A config symlink to a function instance calls `usb_get_function()` and stashes the resulting `usb_function` on `cfg->func_list` until bind.
- Writing a non-empty UDC name to the root `UDC` attribute registers the embedded gadget driver. Writing an empty string unregisters it.
- `configfs_composite_bind()` prepares the embedded composite device, validates that at least one config and function exist, attaches strings, copies WebUSB/OS settings, creates OTG descriptors if needed, adds functions to configs with `usb_add_function()`, checks each config, prepares the OS descriptor request, and resets endpoint autoconfig state.
- Unbind uses `purge_configs_funcs()` to move functions back from active composite config lists to configfs lists, calls function unbind callbacks, cleans composite state, clears gadget data, and resets deactivation state.
- Setup/disconnect/reset/suspend/resume wrappers guard against concurrent unbind before calling the composite core.

## Dependencies
- Uses configfs core APIs, kernel allocation/string conversion/NLS helpers, USB composite/gadget configfs interfaces, function utility macros, WebUSB definitions, and `u_os_desc.h`.
- Depends on internal composite functions declared locally: `composite_dev_prepare()` and `composite_os_desc_req_prepare()`.
- Depends on the USB function registry for `usb_get_function_instance()`, `usb_get_function()`, `usb_put_function()`, and function-specific configfs item types.
- Uses `u_ether_configfs.h`-style macros indirectly through function drivers that expose attributes under created function groups.

## Integration Points
- Provides the primary userspace composition path for gadget functions such as ACM, ECM, and EEM in `drivers/usb/gadget/function/`.
- Integrates with `composite.c` for descriptor generation, EP0 setup dispatch, configuration activation, string allocation, OS descriptors, and WebUSB BOS/URL handling.
- The `UDC` attribute is the bridge to the lower USB device controller driver via `usb_gadget_register_driver()` and `usb_gadget_unregister_driver()`.
- Function drivers call `usb_os_desc_prepare_interf_dir()` to expose per-interface compatible IDs and extended properties under their configfs groups.

## Risks
- Most structural changes are blocked while bound, but unlinking functions forces an unregister; races around unbind are mitigated by `spinlock` and `unbind` checks but remain sensitive.
- String languages must have the same number of strings; mismatch fails bind.
- Several descriptor and URL attributes are bounded by USB limits; invalid BCD, language IDs, WebUSB URL lengths, or config attributes return errors.
- Static `otg_desc` is process-global within this file, so OTG descriptor allocation/free must remain serialized with bind/unbind assumptions.
- Extended OS properties adjust lengths based on type conversions; incorrect type/data sequencing can create surprising descriptor sizes.

## Test/Build Signals
- Build with `CONFIG_USB_CONFIGFS` and representative function configs enabled.
- Runtime tests should create a gadget through configfs, add strings/configs/functions, bind to a UDC, enumerate on a host, then unbind and remove all configfs objects without leaks or warnings.
- Exercise invalid object names, duplicate language IDs, more than two languages, busy function/config changes while bound, WebUSB enablement and landing page retrieval, Microsoft OS descriptors, and forced function unlink during bind.
- Inspect dmesg for bind errors from missing configs/functions and for WARNs in release paths indicating leaked config/function/string lists.
