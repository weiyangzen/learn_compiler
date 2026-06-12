# Research: sources/linux/drivers/usb/gadget/legacy/inode.c

## Purpose

`inode.c` implements GadgetFS, a filesystem ABI that lets a user-space process act as a USB gadget driver. Mounting `gadgetfs` creates an EP0/device file named after the selected UDC; after user space writes device and configuration descriptors, the file becomes an event/control endpoint while per-endpoint files are created for bulk, interrupt, or isochronous data I/O.

## Important APIs and Data Structures

`struct dev_data` is the EP0/device object. It tracks the gadget pointer, descriptor blobs, EP0 request, queued `usb_gadgetfs_event` entries, setup-direction flags, current configuration, reference count, wait queue, and superblock. `enum ep0_state` models disabled, opened, unconnected, connected, setup, and unbound modes. `struct ep_data` wraps a non-control `usb_ep`, its preallocated request, endpoint descriptors, state, wait queue, and filesystem name. File operations are split between `ep0_operations` and `ep_io_operations`. The in-kernel `usb_gadget_driver gadgetfs_driver` binds this userspace-facing driver to a UDC.

## Control Flow

`gadgetfs_fill_super()` allocates the device object and EP0 file. `gadget_dev_open()` permits a single opener. The first `dev_config()` write validates a tag-zero descriptor bundle, stores full-speed and optional high-speed configs plus the device descriptor, sets `gadgetfs_driver.max_speed`, and registers the gadget driver. `gadgetfs_bind()` verifies the expected controller name, allocates the EP0 request, creates endpoint files with `activate_ep_files()`, and moves to unconnected state.

EP0 setup requests enter `gadgetfs_setup()`. Basic enumeration requests are answered in-kernel; unrecognized requests, string descriptors, and optionally `SET_CONFIGURATION` are queued as events for user space. `ep0_read()` returns events or control-OUT data, while `ep0_write()` supplies control-IN data or stalls eligible OUT transfers. Endpoint files are opened, configured by writing endpoint descriptors through `ep_config()`, then used for synchronous or AIO `read_iter`/`write_iter` data paths.

## Dependencies

This file depends on VFS/simplefs helpers, user-copy and AIO APIs, wait queues, fasync, refcounts, Linux USB gadget core APIs, `linux/usb/gadgetfs.h`, and `linux/usb/composite.h` for delayed status.

## Integration Points

It registers the `gadgetfs` filesystem and later registers `gadgetfs_driver` with `usb_gadget_register_driver()`. Endpoint files call UDC endpoint operations through `usb_ep_enable()`, `usb_ep_queue()`, halt, FIFO status, and FIFO flush APIs. Control requests not handled locally become user-visible `GADGETFS_SETUP` events.

## Risks

The ABI relies on strict state transitions and single-open EP0 semantics. Concurrent EP0 readers can lose events. Descriptor validation is partial and trusts user-space ordering. Setup OUT data uses a shared EP0 request and deferred cleanup. AIO completion drops locks and may copy to a user mm from workqueue context, so lifetime and cancellation paths are sensitive.

## Test and Build Signals

Build with `CONFIG_USB_GADGETFS`. Runtime signals include a successful `mount -t gadgetfs`, descriptor write to `/dev/gadget/$UDC`, connect/setup/disconnect events, endpoint file creation, successful endpoint descriptor writes, and host enumeration. Regression tests should include blocking and nonblocking EP0 reads, wrong-direction endpoint halts, AIO cancellation, disconnect during pending I/O, and full/high-speed descriptor selection.
