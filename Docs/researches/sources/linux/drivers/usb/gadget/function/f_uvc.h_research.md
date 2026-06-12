# Research: sources/linux/drivers/usb/gadget/function/f_uvc.h

## Purpose
`f_uvc.h` is the narrow public header for the UVC gadget function implementation. It forward-declares `struct uvc_device` and exposes the small set of function-level operations that other UVC gadget files need without including the full `f_uvc.c` internals.

## Important APIs/data structures
The only data type named here is the opaque `struct uvc_device`. The exported prototypes are `uvc_function_setup_continue()`, `uvc_function_connect()`, and `uvc_function_disconnect()`. These correspond to delayed EP0 status continuation and function activation/deactivation.

## Control flow
Callers use `uvc_function_setup_continue()` after userspace has prepared a UVC control response and optionally needs the video endpoint disabled before continuing the composite setup transaction. `uvc_function_connect()` activates the initially deactivated UVC function, and `uvc_function_disconnect()` deactivates it while guarding against unbind races in the implementation.

## Dependencies
The header has only include guards and a forward declaration, so it avoids pulling in USB, V4L2, or UVC descriptor headers. Its implementation dependencies live in `f_uvc.c`.

## Integration points
This header is the integration boundary between the core UVC function and companion files such as V4L2 ioctl/event handling or video streaming code. It lets those files control USB function state while keeping `struct uvc_device` layout ownership elsewhere.

## Risks
The header does not document locking or lifetime rules. Callers must know from implementation context that disconnect is mutex-protected against unbind and that setup continuation interacts with composite delayed status semantics.

## Test/build signals
Build signals are compile-time: any mismatch between these prototypes and `f_uvc.c` or its callers will fail. Runtime validation is indirect through successful UVC control responses and V4L2-triggered connect/disconnect behavior.
