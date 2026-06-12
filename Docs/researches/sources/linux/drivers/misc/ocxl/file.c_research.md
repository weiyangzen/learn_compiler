# Research: sources/linux/drivers/misc/ocxl/file.c

## Purpose
`file.c` exposes OCXL AFUs as character devices under `/dev/ocxl/`. It handles AFU open/close, ioctls for attach/metadata/IRQ/eventfd/features, mmap of per-process MMIO and IRQ trigger pages, polling and reading kernel events, and registration of per-AFU device nodes.

## Important APIs/data structures
Global character-device state includes `ocxl_dev`, `minors_idr`, and `ocxl_class`. `struct ocxl_file_info` links a device node to an AFU. File operations are `ocxl_afu_fops`. Main ioctl helpers include attach, metadata, P9 wait enablement, features, IRQ allocation/free, and IRQ eventfd setup. Event output uses `struct ocxl_kernel_event_header` and XSL fault event bodies from `<uapi/misc/ocxl.h>`.

## Control flow
`ocxl_file_init()` allocates the major range and registers the class. `ocxl_file_register_afu()` allocates a minor, initializes a device under the OCXL class, registers sysfs, adds a cdev, and stores the file info in AFU private data. Opening an AFU device resolves file info by minor, allocates an OCXL context, and stores it in `file->private_data`. Ioctls attach the context, allocate/free IRQs, map IRQs to eventfds, return metadata/features, or enable P9 wait. mmap delegates to `ocxl_context_mmap()`. read/poll report XSL fault events. release detaches, clears mapping, wakes waiters, and frees the context unless detach returned `-EBUSY`.

## Dependencies
The file depends on fs/cdev/class APIs, IDR, poll, eventfd, user-copy, PowerPC register/TIDR helpers, OCXL UAPI, OCXL context/IRQ/sysfs helpers, and AFU metadata from core/config.

## Integration points
`core.c` and PCI glue register/unregister AFUs through this file. `context.c` owns attach, mmap, and detach behavior. `afu_irq.c` implements IRQ allocation and eventfd callback registration. Sysfs integration is delegated to `ocxl_sysfs_register_afu()` and `ocxl_sysfs_unregister_afu()`.

## Risks
Device-node lifetime crosses cdev, class device, sysfs, minor IDR, and AFU references; error paths must release in the right order. Event reads require a buffer large enough for header plus max body and only support offset zero. A closed context rejects ioctls with `-EIO`. If detach returns `-EBUSY`, release intentionally leaks the context/PASID until link reset cleanup is possible.

## Test/build signals
Build requires OCXL UAPI and PowerPC-specific helpers. Runtime signals include class and major registration, `/dev/ocxl/<afu>` creation, open/context allocation, attach ioctl success, mmap of MMIO and IRQ offsets, eventfd IRQ delivery, XSL fault polling/reading, and clean unregister on AFU removal.
