# Research: sources/linux/drivers/usb/gadget/function/f_fs.c

## Purpose

`f_fs.c` implements the FunctionFS USB composite function, exposing a `functionfs` pseudo-filesystem where userspace supplies USB descriptors and strings through `ep0`, then exchanges endpoint data through generated `epN` files. It bridges userspace protocol implementations with the kernel USB gadget composite framework: userspace owns class/vendor control handling and data payloads, while this driver validates descriptors, allocates composite interfaces/endpoints, queues USB requests, and reports bind, enable, disable, setup, suspend, resume, and unbind events.

The file also provides configfs-facing USB function registration for `ffs`, FunctionFS device bookkeeping, optional eventfd notifications, OS descriptor support, asynchronous endpoint I/O, scatter-gather buffering, and DMA-buf attach/transfer ioctls.

## Important APIs and Data Structures

- `struct ffs_function` is the per-bound USB function object. It contains the composite `struct usb_function`, a pointer to `struct ffs_data`, endpoint state in `struct ffs_ep *eps`, interface number mapping in `interfaces_nums`, endpoint reverse mapping in `eps_revmap`, and current alternate settings.
- `struct ffs_ep` maps one logical FunctionFS endpoint to a concrete `struct usb_ep`, one reusable synchronous `struct usb_request`, speed-specific endpoint descriptors, and the logical endpoint number.
- `struct ffs_epfile` backs each generated endpoint file. It stores the parent `ffs_data`, enabled endpoint pointer, endpoint direction/type flags, a mutex for endpoint request access, read-side overflow buffering, and DMA-buf attachment state.
- `struct ffs_io_data` carries synchronous or asynchronous read/write state across `ffs_epfile_io()`, including the `kiocb`, iterator, allocated buffer or scatterlist, USB request, completion, and status.
- `struct ffs_dmabuf_priv` and `struct ffs_dma_fence` track imported DMA-bufs, mapped SG tables, endpoint/request association, fence context, and asynchronous completion signalling for `FUNCTIONFS_DMABUF_*` ioctls.
- `struct ffs_desc_helper` collects descriptor parse results, especially interface count and endpoint count consistency across full/high/super speed descriptor sets.
- File operations are split between `ffs_ep0_operations` for control/configuration and `ffs_epfile_operations` for endpoint data files.
- Registration and integration APIs include `DECLARE_USB_FUNCTION_INIT(ffs, ffs_alloc_inst, ffs_alloc)`, `ffs_name_dev()`, `ffs_single_dev()`, filesystem registration through `ffs_fs_type`, and configfs attributes through `ffs_func_type`.

## Control Flow

Mounting `functionfs` starts in `ffs_fs_get_tree()`. It creates a new `ffs_data`, applies mount options, acquires a named FunctionFS device through `ffs_acquire_dev()`, and builds a superblock in `ffs_sb_fill()` with a root directory plus the initial `ep0` file.

Userspace configures the function by opening and writing `ep0`. During `FFS_READ_DESCRIPTORS`, `ffs_ep0_write()` copies the descriptor blob and passes it to `__ffs_data_got_descs()`, which validates the magic, flags, counts, optional eventfd, normal descriptors, optional Microsoft OS descriptors, and speed-set consistency. During `FFS_READ_STRINGS`, the next write goes to `__ffs_data_got_strings()`, then `ffs_epfiles_create()` creates one endpoint file per parsed endpoint and the state becomes `FFS_ACTIVE`. `ffs_ready()` marks the backing device descriptor-ready and may call a ready callback.

When a composite gadget binds the function, `ffs_func_bind()` calls `ffs_do_functionfs_bind()` and `_ffs_func_bind()`. The bind path allocates one backing memory chunk for endpoints, descriptor pointer arrays, interface maps, OS descriptor tables, rewritten raw descriptors, and OS extended properties. It first walks endpoint descriptors with `__ffs_func_bind_do_descs()` to autoconfigure physical endpoints and save speed-specific descriptors, then walks again with `__ffs_func_bind_do_nums()` to allocate composite interface IDs, translate strings, and rewrite interface/endpoint references. If OS strings are enabled, `__ffs_func_bind_do_os_desc()` materializes compatibility and extended-property tables. A `FUNCTIONFS_BIND` event is queued.

Alternate-setting changes enter `ffs_func_set_alt()`. It disables any previously active endpoints, handles deactivated state reset, records `ffs->func`, enables endpoints through `ffs_func_eps_enable()`, wakes endpoint open/read/write waiters, and emits `FUNCTIONFS_ENABLE`. `ffs_func_disable()` disables endpoints and emits `FUNCTIONFS_DISABLE` if still active. `ffs_func_unbind()` drains asynchronous completions, emits `FUNCTIONFS_UNBIND`, releases FunctionFS binding state when the last reference drops, frees endpoint requests, and frees the combined descriptor allocation.

Control requests are routed through `ffs_func_setup()` after request matching in `ffs_func_req_match()`. The setup handler reverse-maps real interface or endpoint numbers to FunctionFS-visible values, stores the control request in `ffs->ev.setup`, queues a `FUNCTIONFS_SETUP` event, and returns delayed status for zero-length setup requests. Userspace consumes events by reading `ep0`; `__ffs_ep0_read_events()` marks setup state pending for setup events. Userspace completes pending OUT setup requests by reading `ep0`, completes IN setup requests by writing `ep0`, or stalls incompatible directions through `__ffs_ep0_stall()`.

Endpoint file reads and writes use `ffs_epfile_read_iter()` and `ffs_epfile_write_iter()`, which populate `ffs_io_data` and call `ffs_epfile_io()`. That common path waits for an enabled endpoint, determines whether the operation should halt the endpoint or queue data, allocates normal or SG buffers, copies user data for writes, queues USB requests synchronously or asynchronously, and handles completion. Synchronous reads split excess data into `epfile->read_buffer`; asynchronous reads warn and may drop excess because there is no wakeup path for buffered leftovers.

DMA-buf ioctls extend endpoint files. `FUNCTIONFS_DMABUF_ATTACH` imports and maps a DMA-buf for the endpoint direction. `FUNCTIONFS_DMABUF_DETACH` cancels pending transfer and drops the attachment. `FUNCTIONFS_DMABUF_TRANSFER` validates flags and length, waits on reservation fences, installs a new DMA fence, queues an SG-backed USB request, and signals the fence from `ffs_epfile_dmabuf_io_complete()`.

## Dependencies

The file depends heavily on the USB gadget composite framework: `struct usb_function`, `struct usb_configuration`, endpoint autoconfiguration, endpoint enable/disable, request allocation, request queuing/dequeuing, control endpoint state, descriptors, string IDs, and OS descriptor tables. It uses `u_fs.h` for `struct ffs_data`, `struct ffs_dev`, and option structures, `u_os_desc.h` for OS descriptor helpers, and `configfs.h` for configfs composite integration.

Kernel filesystem dependencies include `fs_context`, simplefs helpers, inodes, dentries, mount option parsing, and file operations. User data movement uses `copy_to_user`, `memdup_user`, `copy_to_iter`, and `copy_from_iter_full`. Concurrency uses mutexes, spinlocks, completions, wait queues, workqueues, reference counts, and krefs. Optional notification and zero-copy paths depend on eventfd, scatterlist/vmalloc/page helpers, DMA-buf attachments, DMA reservation locks, and DMA fences.

## Integration Points

- Userspace mounts `functionfs`, writes descriptors and strings to `ep0`, reads FunctionFS events from `ep0`, and performs endpoint I/O through generated endpoint files.
- Configfs creates `ffs` function instances through `ffs_alloc_inst()` and `ffs_alloc()`, with a read-only `ready` attribute exposing descriptor readiness.
- The USB composite core calls the `usb_function` hooks installed by `ffs_alloc()`: bind, unbind, set_alt, get_alt, disable, setup, req_match, suspend, resume, and free.
- Legacy or external gadget code can name and constrain devices using exported `ffs_name_dev()` and `ffs_single_dev()`.
- OS descriptor integration is populated into `usb_function.os_desc_table` when the composite device uses the OS string.
- Optional `FUNCTIONFS_EVENTFD` descriptors connect event delivery to an eventfd context.
- Endpoint ioctls integrate with gadget endpoint operations for FIFO status, FIFO flush, clear halt, endpoint reverse mapping, descriptor retrieval, and DMA-buf transfer.

## Risks

Descriptor parsing and rewriting are high-risk because malformed userspace descriptor blobs can affect endpoint allocation, interface numbering, string indexing, and OS descriptor memory layout. The code validates lengths, counts, unsupported descriptor types, endpoint consistency across speeds, and OS descriptor structure, but any future descriptor type addition must preserve those invariants.

Concurrency is delicate. Setup state transitions use `cmpxchg`, endpoint files coordinate `epfile->ep` under `eps_lock`, and `read_buffer` has a special `READ_BUFFER_DROP` state to avoid use-after-free between reads and endpoint disable. Changes around endpoint disable, epfile release, or asynchronous completion must account for these ownership rules.

The synchronous and asynchronous data paths differ. Synchronous reads can split oversized OUT transfers into later reads, while asynchronous reads may drop excess data after warning. This behavior matters for userspace ABI expectations and UDCs that require max-packet-aligned OUT buffers.

DMA-buf transfer has multiple lifetime and locking surfaces: DMA reservation locks, attachment references, request cancellation, fence signalling, and workqueue cleanup. Incorrect ordering can deadlock, leak attachments, signal fences incorrectly, or leave `priv->ep`/`priv->req` stale.

Device lifecycle has many states: `FFS_READ_DESCRIPTORS`, `FFS_READ_STRINGS`, `FFS_ACTIVE`, `FFS_DEACTIVATED`, and `FFS_CLOSING`. The `no_disconnect` path deactivates and later resets through work; mistakes here can make configfs unregister at the wrong time or leave stale endpoint files.

## Test and Build Signals

Useful build signals include compiling this file with FunctionFS, configfs gadget, eventfd, DMA-buf, and scatter-gather capable gadget configurations enabled. Because the file imports `DMA_BUF`, configurations without compatible DMA-buf symbols should catch missing dependency issues.

Functional signals include mounting `functionfs`, writing valid and invalid descriptor/string blobs, confirming endpoint files appear with expected names, binding through configfs, and watching `FUNCTIONFS_BIND`, `FUNCTIONFS_ENABLE`, `FUNCTIONFS_SETUP`, `FUNCTIONFS_DISABLE`, `FUNCTIONFS_UNBIND`, suspend, and resume events. Endpoint tests should cover blocking and nonblocking read/write, halt behavior caused by wrong-direction file operations, endpoint descriptor ioctls, clear-halt/FIFO ioctls, and unbind while I/O is pending.

Descriptor tests should cover full/high/super-speed count mismatches, invalid lengths, endpoint address mismatches across speeds, string count underflow, `FUNCTIONFS_VIRTUAL_ADDR`, `FUNCTIONFS_ALL_CTRL_RECIP`, `FUNCTIONFS_CONFIG0_SETUP`, and Microsoft OS descriptor validation. DMA-buf tests should cover attach, duplicate lookup, transfer length validation, nonblocking reservation-lock failures, detach during in-flight transfer, release with pending transfer, and fence error propagation.
