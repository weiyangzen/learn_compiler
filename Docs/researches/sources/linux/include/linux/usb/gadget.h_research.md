# Research: sources/linux/include/linux/usb/gadget.h

## Purpose
Defines the Linux USB gadget-side core API: endpoint I/O requests, device-controller operations, gadget driver registration, descriptor helpers, DMA request mapping, and endpoint autoconfiguration. It is the main contract between gadget function drivers and USB device controller (UDC) drivers.

## Important APIs/Data Structures
`struct usb_request` is the gadget-side transfer object, analogous to a host `urb`, with buffer, DMA, scatterlist, completion, status, and stream/short-packet flags. `struct usb_ep_ops` and `struct usb_ep` model endpoint hardware and queue/dequeue, halt, wedge, FIFO, and request allocation methods. `struct usb_gadget_ops` and `struct usb_gadget` model controller-wide operations, connection state, speed capabilities, OTG flags, quirks, and device-model embedding. `struct usb_gadget_driver` supplies bind, setup, disconnect, suspend/resume, reset, and speed metadata for function drivers. String and descriptor helpers include `usb_gadget_get_string`, `usb_descriptor_fillbuf`, `usb_copy_descriptors`, `usb_assign_descriptors`, and OTG descriptor helpers.

## Control Flow
UDC drivers initialize and register `usb_gadget` instances, expose endpoints, and implement `usb_ep_ops`/`usb_gadget_ops`. Gadget drivers register with `usb_gadget_register_driver`, bind to a UDC, answer ep0 `setup()` requests, enable endpoints, allocate `usb_request`s, queue them, and receive non-sleeping completions. Disconnect, bus reset, suspend, resume, and VBUS events are pushed from UDC/core helpers back into the gadget driver. Endpoint autoconfiguration maps function descriptors to controller endpoints before activation.

## Dependencies
Includes core kernel infrastructure (`device`, `list`, `workqueue`, `configfs`, `scatterlist`, `cleanup`) and USB Chapter 9 definitions from `linux/usb/ch9.h`. DMA helpers depend on `CONFIG_HAS_DMA`; most operational calls have stubs when `CONFIG_USB_GADGET` is disabled. OTG capability checks depend on `CONFIG_USB_OTG`.

## Integration Points
Integrates with the Linux driver model through embedded `struct device`, configfs string handling through `struct gadget_string`, UDC core registration, gadget function descriptors through `struct usb_function`, and OTG/remote wakeup state. Network gadget code can consult quirks such as `quirk_avoids_skb_reserve`; endpoint matching is shared by composite functions and hardware UDCs.

## Risks
Completion callbacks run with interrupts disabled and must not sleep. DMA ownership is subtle because requests may be pre-mapped, scatter-gather mapped, or controller-mapped. Descriptor mismatch with endpoint capabilities causes enumeration failures. Quirk flags alter expected behavior for ZLPs, stalls, alternate settings, and OUT buffer alignment. The disabled-config stubs return success-like values, so callers must rely on Kconfig coverage to avoid silent no-op behavior.

## Test/Build Signals
Build coverage comes from `CONFIG_USB_GADGET`, `CONFIG_HAS_DMA`, and `CONFIG_USB_OTG` combinations. Functional signals include gadget enumeration, ep0 request handling, endpoint queue/dequeue completion, DMA map/unmap paths, suspend/resume, VBUS connect/disconnect, descriptor validation, and autoconfig endpoint selection across FS/HS/SS/SSP descriptors.
