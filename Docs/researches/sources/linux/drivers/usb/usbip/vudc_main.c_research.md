# Research: sources/linux/drivers/usb/usbip/vudc_main.c

## Purpose
`vudc_main.c` is the module entry point for the USB/IP virtual USB device controller. It registers a platform driver named by `GADGET_NAME`, creates the requested number of emulated controller platform devices, and tears them down during module exit.

## Important APIs/data structures
The key module parameter is `vudc_number`, exposed as `num`, which controls how many emulated controllers are instantiated. `vudc_driver` binds `vudc_probe`, `vudc_remove`, and `vudc_groups` into the platform driver model. `vudc_devices` tracks allocated `struct vudc_device` objects so cleanup can delete the platform devices and drop their references.

## Control flow
`vudc_init()` first rejects disabled USB support and invalid controller counts. It registers the platform driver, then loops from zero to `vudc_number - 1`, calling `alloc_vudc_device()`, `platform_device_add()`, and adding each successfully probed device to `vudc_devices`. If any allocation, add, or probe check fails, it walks the list with `list_for_each_entry_safe()`, deletes each platform device, releases it with `put_vudc_device()`, and unregisters the driver. `vudc_cleanup()` performs the same list teardown on module unload.

## Dependencies
This file depends on Linux module, list, and device APIs plus `vudc.h` declarations for the gadget driver callbacks and device lifetime helpers. It also depends on `usb_disabled()` from the USB core and on platform bus registration.

## Integration points
The platform driver's `.driver.dev_groups = vudc_groups` connects the sysfs attributes implemented in `vudc_sysfs.c`. The `.probe` and `.remove` callbacks connect this module-level device creation to the larger virtual UDC implementation, while `module_init()` and `module_exit()` make the file the load/unload boundary.

## Risks
The major risk is partial initialization: a platform device may be added even if its probe failed, so the explicit `platform_get_drvdata()` check is important. The list only tracks devices after `platform_device_add()`, so paths before `list_add_tail()` must release the current object directly. Invalid `num` values are rejected, but very large values could still stress memory or platform-device registration.

## Test/build signals
Build coverage comes from compiling the USBIP virtual UDC module with this file linked into the driver. Runtime signals include successful module load with `num=N`, creation of N platform devices, visible sysfs groups on the device, and clean unload without leaked platform devices.
