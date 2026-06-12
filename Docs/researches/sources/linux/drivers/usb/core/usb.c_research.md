# Research: sources/linux/drivers/usb/core/usb.c

## Purpose
`usb.c` is the host-side USB core utility and lifecycle file. It is not a device driver; it provides common exported helpers for endpoint discovery, interface lookup, device allocation/refcounting, DMA buffer allocation, descriptor parsing, bus notifications, debugfs setup, and subsystem init/exit.

## Important APIs/Data Structures
- Module parameters: `nousb` disables USB when built in, and `autosuspend` sets the default PM autosuspend delay when `CONFIG_PM` is enabled.
- Exported helpers include `usb_disabled`, `usb_find_common_endpoints`, `usb_find_common_endpoints_reverse`, `usb_check_bulk_endpoints`, `usb_check_int_endpoints`, `usb_find_alt_setting`, `usb_ifnum_to_if`, `usb_altnum_to_altsetting`, `usb_find_interface`, `usb_for_each_dev`, `usb_alloc_dev`, `usb_get_dev`, `usb_put_dev`, `usb_get_intf`, `usb_put_intf`, `usb_intf_get_dma_device`, `usb_lock_device_for_reset`, `usb_get_current_frame_number`, `__usb_get_extra_descriptor`, coherent/noncoherent DMA alloc/free helpers, and periodic payload helpers.
- `usb_device_type` defines release, uevent, devnode, and PM callbacks for USB device objects.
- `usb_bus_nb` is a notifier that attaches/removes sysfs files for USB devices and interfaces on bus add/delete events.

## Control Flow
Endpoint lookup routines initialize output pointers, walk current descriptors, and return success only after all requested endpoint kinds are found. Interface lookup helpers traverse active configuration arrays or bus devices without assuming sequential interface or alternate-setting numbers. `usb_alloc_dev` allocates and initializes a `struct usb_device`, takes an HCD reference, initializes EP0, assigns topology names/routes, links parent and firmware nodes, applies authorization policy, and records PM timing. `usb_init` performs staged subsystem startup with unwind labels; `usb_exit` tears the same registrations down and destroys the bus IDR.

## Dependencies
This file depends on Linux USB core types from `<linux/usb.h>` and `<linux/usb/hcd.h>`, driver core bus/device APIs, PM callbacks, debugfs, DMA APIs, OF helpers, and local `hub.h`/`trace.h`. It calls many USB-core routines declared elsewhere, including hub, sysfs, devio, usbfs, generic driver, ACPI, HCD buffer, and configuration cleanup functions.

## Integration Points
The file is registered through `subsys_initcall(usb_init)` and `module_exit(usb_exit)`. Exported symbols are consumed by host controller drivers and USB interface drivers. Device creation integrates with HCD `alloc_dev`, sysfs groups, uevents, `/dev/bus/usb/%03d/%03d` naming, debugfs `devices`, usbfs, usbmisc class, hub initialization, and the generic USB device driver.

## Risks
Endpoint helpers rely on valid descriptors and current altsettings supplied by enumeration code. `usb_find_interface` drops the reference from `bus_find_device` before returning the typed pointer, so callers rely on normal USB driver lifetime guarantees. `usb_lock_device_for_reset` polls for one second to avoid reset/disconnect deadlocks but can still return transient errors. `__usb_get_extra_descriptor` must reject malformed descriptor lengths to avoid walking outside the buffer. DMA helpers require matching free parameters and valid `dev->bus`/HCD state.

## Test/Build Signals
Build coverage is from the USB core object and depends on host-side USB support. Runtime signals include module parameter behavior (`nousb`, `autosuspend`), successful `usb_init` registration chain, debugfs `/sys/kernel/debug/usb/devices`, sysfs file add/remove notifications, USB device allocation traces, and exported helper use by USB class/interface drivers. Failure logs include bogus descriptor messages, alternate-setting debug messages, reset-lock error returns, and init unwind failures.
