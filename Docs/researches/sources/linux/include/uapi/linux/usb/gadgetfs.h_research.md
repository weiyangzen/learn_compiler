# Research: sources/linux/include/uapi/linux/usb/gadgetfs.h

## Purpose
This header defines the legacy GadgetFS userspace ABI for implementing USB gadgets through filesystem endpoints.

## Important APIs/Data Structures
`enum usb_gadgetfs_event_type` covers connect, disconnect, setup, suspend, and resume events. `struct usb_gadgetfs_event` carries the event type and setup packet payload when relevant. Endpoint ioctls include FIFO status, FIFO flush, and clear halt.

## Control Flow
Userspace writes descriptors, reads gadget events from the control endpoint, handles setup requests, and performs endpoint file I/O. Endpoint ioctls inspect and recover endpoint FIFO/halt state.

## Dependencies
It depends on USB chapter 9 request structures and ioctl support from related headers.

## Integration Points
It integrates userspace USB gadget implementations with the kernel gadget controller layer.

## Risks
GadgetFS is low-level and timing-sensitive. Userspace must correctly handle setup events and endpoint halt/FIFO state to keep host enumeration and transfers working.

## Test/Build Signals
Build signals include compiling GadgetFS programs. Runtime signals include successful descriptor submission, host enumeration, setup event handling, and endpoint I/O.
