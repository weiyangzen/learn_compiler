# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-main.c

## Purpose

`pvrusb2-main.c` is the pvrusb2 kernel module entry point and USB driver registration file. It owns module metadata, the global debug parameter, USB probe/disconnect hooks, attach setup for V4L2/DVB/sysfs layers, and module init/exit ordering.

## Important APIs and Data Structures

The file defines `pvrusb2_debug` with a default trace mask and exposes it as the `debug` module parameter. It defines a `struct usb_driver pvr_driver` with name `pvrusb2`, `pvr2_device_table`, `pvr_probe`, and `pvr_disconnect`.

Local functions include `pvr_setup_attach`, `pvr_probe`, `pvr_disconnect`, `pvr_init`, and `pvr_exit`.

## Control Flow

On module init, `pvr_init` initializes global pvrusb2 context state, creates the sysfs class, registers the USB driver, and logs version/debug information. USB probe creates a pvrusb2 context with `pvr_setup_attach` as the attach callback and stores it with `usb_set_intfdata`.

`pvr_setup_attach` creates V4L2 integration, optional DVB integration when configured, and sysfs integration. Disconnect clears the interface data and asks the context layer to disconnect. Module exit deregisters the USB driver, tears down global context state, and destroys the sysfs class.

## Dependencies

The file depends on Linux kernel, errno, module, USB, and V4L2 headers. It integrates with `pvrusb2-hdw.h`, device attribute tables, context management, debug tracing, V4L2 layer creation, and sysfs creation.

## Integration Points

This is the top-level integration point between the Linux USB core and the pvrusb2 subsystem. It relies on `pvr2_context_create` to build the hardware context and on the attach callback to wire V4L2, DVB, and sysfs layers to that context.

## Risks

Initialization ordering matters. If USB registration succeeds after sysfs class creation, exit must deregister USB and destroy context users before unregistering the class. Probe failure only returns `-ENOMEM` when context creation fails, so deeper initialization errors are represented inside the created context rather than as USB probe failures.

## Test and Build Signals

Build signals include successful module compilation with and without DVB/sysfs configuration. Runtime signals include successful `usb_register`, device probe creating a context, V4L2/sysfs attach paths running, disconnect invoking context cleanup, and clean module unload without leaked class devices or USB interface data.
