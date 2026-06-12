# Research: sources/linux/drivers/infiniband/core/uverbs_main.c

## Purpose

`uverbs_main.c` is the main character-device implementation for InfiniBand userspace verbs. It registers the `uverbs` RDMA client, creates `/dev/infiniband/uverbsN` character devices, handles open, close, legacy `write()` commands, modern `ioctl()` dispatch, mmap setup and revocation, event file operations, and device removal/disassociation.

## Important APIs and Data Structures

The file defines the `uverbs_fops`, `uverbs_mmap_fops`, `uverbs_event_fops`, and `uverbs_async_event_fops` operation tables. It exports support routines such as `ib_uverbs_get_ucontext_file()`, `uverbs_dealloc_mw()`, `ib_uverbs_release_ucq()`, `ib_uverbs_release_uevent()`, `ib_uverbs_detach_umcast()`, `ib_uverbs_release_file()`, event handlers for CQ/QP/WQ/SRQ/device events, `ib_uverbs_init_event_queue()`, `ib_uverbs_init_async_event_file()`, `uverbs_user_mmap_disassociate()`, and `rdma_user_mmap_disassociate()`.

Central structures include `ib_uverbs_device`, `ib_uverbs_file`, `ib_uverbs_event_queue`, `ib_uverbs_event`, completion and async event file wrappers, and `rdma_umap_priv` tracking for user mmaps. The `uverbs_client` links the file into the RDMA core client lifecycle.

## Control Flow

Module init reserves fixed and dynamic character-device ranges, registers the class, creates the ABI version class attribute, and registers the RDMA client. `ib_uverbs_add_one()` filters unsupported devices, allocates and initializes `ib_uverbs_device`, builds the uAPI, allocates a device number, initializes a cdev, and publishes it. `ib_uverbs_remove_one()` removes the cdev, frees the IDA number, optionally disassociates hardware resources immediately, waits for users if needed, and releases the device reference.

`ib_uverbs_open()` validates that the underlying RDMA device still exists, checks namespace access, optionally pins the low-level module, allocates an `ib_uverbs_file`, initializes uobject, mmap, and disassociation state, and inserts the file into the device list. `ib_uverbs_close()` destroys file hardware resources, unlinks the file, and drops its kref.

Legacy `write()` uses `uapi_get_method()` and `verify_hdr()` to parse old command headers and extended command headers, sets up core and driver `ib_udata`, invokes the write handler, and finalizes a newly created uobject if one was set. `mmap()` obtains a live ucontext under SRCU and calls the provider `mmap` op while protected by the disassociation lock. The `rdma_umap_ops` callbacks duplicate, close, or fault revoked VMAs.

## Dependencies

The file depends on Linux char-device, file, poll, anon-inode, mmap, SRCU, and module APIs. RDMA dependencies include `rdma/ib.h`, `rdma/uverbs_std_types.h`, `rdma/rdma_netlink.h`, `rdma/ib_ucaps.h`, `uverbs.h`, `core_priv.h`, and `rdma_core.h`.

## Integration Points

`uverbs_main.c` is the outer integration layer for `uverbs_ioctl.c`, `uverbs_uapi.c`, the standard object handlers, RDMA netlink device discovery, sysfs attributes, and low-level provider callbacks. Event producers in CQ/QP/WQ/SRQ objects enqueue into queues read through event file descriptors. Mmap tracking integrates with `rdma_user_mmap_entry` ownership and provider reset/disassociation flows.

## Risks

Important risks are lifetime and locking order. File references, device refcounts, module references, SRCU, `lists_mutex`, `hw_destroy_rwsem`, `disassociation_lock`, `umap_lock`, and `mmap_lock` all interact during close and device removal. Event queues must be closed without racing producers. Revoked mmaps must be zapped without leaving live IO mappings. The legacy write ABI has compatibility special cases, including the old `DESTROY_CQ` size workaround.

## Test and Build Signals

Build signals come from `drivers/infiniband/core` compilation and module init/exit. Runtime coverage should include opening devices across namespaces, legacy write commands, ioctl commands, event polling and async notification, nonblocking reads, mmap creation, forked VMA duplication, provider reset or removal while files are open, and module unload with outstanding FDs.
