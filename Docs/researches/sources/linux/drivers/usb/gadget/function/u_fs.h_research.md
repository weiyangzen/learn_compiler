# Research: sources/linux/drivers/usb/gadget/function/u_fs.h

## Purpose
This header defines internal FunctionFS utility state shared between the FunctionFS filesystem side and USB composite function side.

## Important APIs and Data Structures
`struct ffs_dev` records a named FunctionFS device, mount/descriptor readiness, single-device mode, callbacks for ready/closed/acquire/release, and list membership. `enum ffs_state` models descriptor/string input, active operation, deactivated no-disconnect mode, and closing. `enum ffs_setup_state` tracks pending or cancelled setup requests. `struct ffs_data` is the core runtime object: gadget pointer, mutexes/spinlocks, ep0 request/completion, refcount, open count, event queue, state flags, active function, raw descriptors/strings, endpoint address map, file permissions, eventfd, workqueue, no-disconnect flag, reset work, and endpoint files. `struct f_fs_opts` stores the USB function instance, associated `ffs_dev`, refcount, and configfs bypass flag.

## Control Flow
FunctionFS starts by reading descriptors and strings from userspace into `ffs_data`, transitions to active after callbacks/bind readiness, services ep0 setup events through the setup-state machine, and may enter deactivated or closing state when files close. `ffs_dev_lock()` and `ffs_dev_unlock()` wrap the global `ffs_lock` for device-list coordination.

## Dependencies
The header depends on USB composite, list, mutex, workqueue, refcount, completion, waitqueue, superblock, eventfd, descriptor, and endpoint-file types supplied by the FunctionFS implementation.

## Integration Points
`f_fs.c` and FunctionFS filesystem code consume this state to connect userspace-provided descriptors and endpoint files to a composite gadget. Configfs function instances use `f_fs_opts` to bind a named FunctionFS mount into a gadget configuration.

## Risks
The state machine is sensitive to userspace timing, especially pending setup cancellation and `no_disconnect` deactivation. Descriptor buffers contain multiple internal pointer views, so lifetime rules must be strict. Endpoint operations are split between ep0 mutex protection and non-ep0 spinlock protection.

## Test and Build Signals
Build coverage requires FunctionFS and USB composite support. Runtime signals include descriptor/string write acceptance, epfile creation, ep0 event delivery, clean callback invocation, correct no-disconnect deactivation/reactivation, and safe teardown with open files or pending setup events.
