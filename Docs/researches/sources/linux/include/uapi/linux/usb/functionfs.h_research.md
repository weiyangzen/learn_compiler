# Research: sources/linux/include/uapi/linux/usb/functionfs.h

## Purpose
This header defines the FunctionFS userspace ABI for implementing USB gadget functions from userspace, including descriptor and string formats, event delivery, endpoint ioctls, and DMA-BUF transfer support.

## Important APIs/Data Structures
It defines FunctionFS descriptor flags, endpoint descriptor variants, DFU functional descriptors, descriptor header formats, Microsoft OS descriptor formats, string-table headers, `enum usb_functionfs_event_type`, and `struct usb_functionfs_event`. Endpoint ioctls include FIFO status/flush, clear halt, interface and endpoint reverse maps, endpoint descriptor query, DMA-BUF attach/detach, and DMA-BUF transfer requests.

## Control Flow
Userspace writes descriptors and strings to FunctionFS, receives bind/enable/setup/disable/suspend/resume events, responds to setup requests, and performs endpoint I/O. Endpoint ioctls inspect or control FIFO/endpoint state and optionally transfer data from attached DMA-BUFs.

## Dependencies
It depends on Linux types, ioctl support, and USB descriptor definitions from related headers.

## Integration Points
It integrates configfs USB gadget composition, userspace function daemons, endpoint file descriptors, and DMA-BUF-backed data movement.

## Risks
Descriptor headers use versioned layouts and flags. Userspace must provide descriptors in exactly the expected order and handle setup events promptly to satisfy USB control timing.

## Test/Build Signals
Build signals include compiling FunctionFS daemons against descriptor/event structures. Runtime signals include successful gadget binding, host enumeration, endpoint reverse-map queries, and working endpoint transfers.
