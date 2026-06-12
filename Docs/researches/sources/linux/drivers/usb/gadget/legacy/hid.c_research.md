# Research: sources/linux/drivers/usb/gadget/legacy/hid.c

## Purpose
This file implements the legacy `g_hid` HID composite gadget. It collects HID function descriptors from platform devices and adds one HID function per descriptor to a single USB configuration.

## Important APIs and Data Structures
The central data structure is `struct hidg_func_node`, which stores a function instance, concrete function, list node, and `struct hidg_func_descriptor *`. Important globals include `hidg_func_list`, `device_desc`, `config_driver`, and `otg_desc`. Main callbacks are `hidg_plat_driver_probe()`, `hidg_plat_driver_remove()`, `hid_bind()`, `do_config()`, `hid_unbind()`, `hidg_init()`, and `hidg_cleanup()`.

## Control Flow
Module init first probes the `hidg` platform driver to collect platform HID descriptors, then probes the composite driver. Bind requires at least one descriptor, obtains a `hid` function instance for each node, copies subclass/protocol/report descriptor options into `f_hid_opts`, assigns strings, allocates OTG descriptors if needed, and registers one configuration. The configuration callback instantiates and adds each HID function, unwinding earlier functions on failure. Cleanup unregisters the composite and platform drivers.

## Dependencies
The file depends on libcomposite, platform-device infrastructure, `linux/usb/g_hid.h` platform data, `u_hid.h`, list helpers, USB strings, and OTG descriptor helpers.

## Integration Points
`USB_G_HID` builds this as `g_hid` and selects `USB_F_HID`. Board or platform code must provide `hidg_func_descriptor` platform data before the composite bind can succeed. Each descriptor becomes a separate HID interface/function in the configuration.

## Risks
No HID functions means bind returns `-ENODEV`. The platform remove path clears the whole global list, so multiple platform devices are not independently removed. Report descriptor pointers are assigned into function options, so descriptor lifetime must exceed gadget use. Error unwind must release all function instances created before a failure.

## Test and Build Signals
Build requires HID gadget function support. Runtime signals include successful platform data probe, one HID interface per descriptor, correct report descriptor behavior from the host, OTG wakeup descriptor handling when applicable, and clean unregister of both platform and composite drivers.
