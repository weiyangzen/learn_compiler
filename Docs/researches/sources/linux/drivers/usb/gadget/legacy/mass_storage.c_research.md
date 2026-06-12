# Research: sources/linux/drivers/usb/gadget/legacy/mass_storage.c

## Purpose

`mass_storage.c` is the legacy composite wrapper for the USB Mass Storage gadget. It does not implement SCSI or bulk-only transport itself; instead it configures and registers the `mass_storage` function from `f_mass_storage`.

## Important APIs and Data Structures

The file defines `msg_device_desc`, device strings, one `usb_configuration`, and global function handles `fi_msg`/`f_msg`. `struct fsg_module_parameters mod_data` and `FSG_MODULE_PARAMETERS()` expose LUN, backing file, removable, CD-ROM, stall, and related mass-storage parameters. The composite driver is `msg_driver`.

## Control Flow

Module loading registers `msg_driver`. `msg_bind()` obtains a `mass_storage` function instance, translates module parameters into `struct fsg_config`, marks the instance as legacy/non-configfs, sets buffer counts and the composite device, creates LUNs, assigns inquiry strings, allocates string IDs, optionally creates an OTG descriptor, and adds the single configuration. `msg_do_config()` gets the actual function object and adds it to the configuration. `msg_unbind()` releases the function, function instance, and OTG descriptor.

## Dependencies

The wrapper depends on USB composite core, `f_mass_storage.h`, `usb_get_function_instance()`, `usb_get_function()`, `usb_add_config()`, `usb_add_function()`, string-ID allocation, OTG descriptor helpers, and mass-storage common helpers such as `fsg_common_create_luns()`.

## Integration Points

It integrates with the composite framework through `module_usb_composite_driver()`. Storage media and behavior are supplied by module parameters consumed by `f_mass_storage`. The gadget requires a serial number through `.needs_serial = 1`.

## Risks

Failure unwinding must remove LUNs, free buffers, and drop the function instance in the right order. Product/vendor IDs are fixed defaults but can be overridden through composite options. Incorrect LUN parameters, missing backing files, or stall settings can cause enumeration success but host storage failures.

## Test and Build Signals

Build with the legacy mass-storage gadget enabled and the mass-storage function available. Runtime smoke tests should bind `g_mass_storage`, verify one configuration named "Linux File-Backed Storage", enumerate on a host as a storage device, perform read/write or read-only media access, and check unload cleans up LUN sysfs entries and function references.
