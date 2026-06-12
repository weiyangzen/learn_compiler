# Research: sources/linux/net/9p/trans_usbg.c

## Purpose
`trans_usbg.c` implements a USB gadget function and matching 9P transport named `usbg`. It lets a USB peripheral-side Linux system mount a 9P export exposed by the USB host through two bulk endpoints.

## Important APIs and Data Structures
`struct f_usb9pfs` combines USB function state with 9P transport state: client pointer, endpoint pointers, one IN and one OUT `usb_request`, completions for send and receive, a spinlock, and negotiated buffer length.

`struct f_usb9pfs_opts` is the configfs-backed function instance with mutable `buflen`, a reference count, and a pointer to `struct f_usb9pfs_dev`. `struct f_usb9pfs_dev` stores the configured tag, active function instance, and `inuse` state. `p9_usbg_trans` registers the 9P transport callbacks.

## Control Flow
USB setup starts in `usb9pfs_alloc_instance()`, which allocates configfs instance state and records it in the global instance list. `usb9pfs_alloc()` creates a concrete USB function. `usb9pfs_func_bind()` allocates an interface number, string ID, bulk endpoints, and descriptors. `usb9pfs_set_alt()` enables endpoints and allocates request objects.

The 9P client attaches via `p9_usbg_create()`, matching the mount source against a configured tag and marking the device in use. `p9_usbg_request()` waits until the prior receive completed, queues the 9P request on the IN endpoint, waits for transmit completion, then queues the OUT request for the reply. `usb9pfs_rx_complete()` parses the 9P response header, finds the matching tag, copies the reply into the request receive buffer, completes the 9P request, and releases the request reference.

## Dependencies
The file depends on USB composite/configfs APIs, endpoint autoconfiguration, descriptor assignment, endpoint queueing, Linux completions, spinlocks, and 9P client parsing/callback functions.

## Integration Points
The USB side is exposed as a composite function through `DECLARE_USB_FUNCTION(usb9pfs, ...)` and `usb_function_register()`. The 9P side registers `p9_usbg_trans` in module init. The configfs instance name becomes the tag matched by `p9_usbg_create()`, and the function `buflen` is copied into the transport max size.

## Risks
The implementation serializes one request/reply transaction through shared endpoint request objects. Completion ordering, disconnects, or USB disable events can leave a request context in flight, so `usb9pfs_clear_tx()` must report errors carefully. Tag matching uses `strncmp(devname, dev->tag, strlen(devname))`, so prefix matches deserve scrutiny. The receive path copies whole USB payloads after validating against request capacity, but malformed headers cause silent dropped completions.

## Test and Build Signals
Build signals require USB gadget/composite support and 9P transport registration with `MODULE_ALIAS_9P("usbg")`. Runtime validation should cover configfs instance creation, `buflen` writes before function allocation, mount by tag, endpoint enable/disable, successful request/reply flow, busy rejection for a second user of the same tag, and disconnect/error completions.
