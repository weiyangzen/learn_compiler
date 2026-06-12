# Research: sources/linux/drivers/usb/core/endpoint.c

## Purpose
This file creates and removes per-endpoint device-model entries used to expose USB endpoint descriptors through sysfs. It turns `struct usb_host_endpoint` descriptor data into `usb_endpoint` child devices with read-only attributes for descriptor fields, transfer type, interval, and direction.

## Important APIs and Data Structures
The private `struct ep_device` stores the endpoint descriptor pointer, owning `struct usb_device`, and embedded `struct device`. `usb_ep_device_type` names the device type as `usb_endpoint` and provides the release callback. `usb_create_ep_devs()` allocates and registers an endpoint device, while `usb_remove_ep_devs()` unregisters it and clears `endpoint->ep_dev`.

The sysfs attributes are built from `ep_dev_attrs`: `bLength`, `bEndpointAddress`, `bmAttributes`, `bInterval`, `wMaxPacketSize`, `interval`, `type`, and `direction`. Helper macros and descriptor helpers such as `usb_endpoint_type()`, `usb_endpoint_maxp()`, `usb_decode_interval()`, `usb_endpoint_xfer_control()`, and `usb_endpoint_dir_in()` interpret endpoint metadata.

## Control Flow
`usb_create_ep_devs()` allocates an `ep_device`, points it at `endpoint->desc` and the parent USB device, assigns the attribute groups and `usb_ep_device_type`, sets the parent device, names it `ep_%02x` using `bEndpointAddress`, and calls `device_register()`. On success it enables async suspend for the endpoint child device and stores the allocated wrapper in `endpoint->ep_dev`. On registration failure it drops the device reference with `put_device()`, allowing the release path to free memory.

`usb_remove_ep_devs()` checks `endpoint->ep_dev`; if present, it calls `device_unregister()` and clears the back pointer. Attribute reads convert descriptor state to strings or numeric values at read time, so sysfs always reflects the descriptor snapshot currently referenced by the endpoint wrapper.

## Dependencies
The file depends on the Linux device model, sysfs attributes, USB endpoint descriptor helpers from `<linux/usb.h>`, allocation helpers, and the usbcore-private declarations in `usb.h`. It assumes the endpoint descriptor storage remains valid until the endpoint device is unregistered and released.

## Integration Points
Endpoint devices are created and removed by USB configuration and interface-management code when configurations or alternate settings are installed or torn down. The parent is normally an interface or USB device-model node, so these endpoint children appear in the same sysfs hierarchy used by user space and diagnostics. The endpoint back pointer `endpoint->ep_dev` lets other usbcore paths avoid duplicate registration and perform cleanup during configuration changes.

## Risks
Descriptor lifetime is the main correctness risk: `ep_device->desc` is a borrowed pointer into `struct usb_host_endpoint`, so endpoint device removal must precede freeing or replacing endpoint descriptors. Duplicate endpoint addresses under the same parent would collide in device naming. The interval display depends on `udev->speed`; malformed or unusual descriptors can still be exposed but may produce "unknown" type or direction derived only from descriptor bits.

## Test and Build Signals
Build coverage requires USB core and sysfs support. Runtime signals include endpoint child devices named `ep_XX` under configured interfaces, correct read-only sysfs values for bulk, interrupt, isochronous, and control endpoints, clean removal on `usb_set_configuration(..., -1)`, disconnect, and alternate-setting changes, and absence of leaked endpoint devices after repeated configuration cycling.
