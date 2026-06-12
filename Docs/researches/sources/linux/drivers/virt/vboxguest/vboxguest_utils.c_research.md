# Research: sources/linux/drivers/virt/vboxguest/vboxguest_utils.c

## Purpose

`vboxguest_utils.c` provides low-level support routines for VirtualBox guest VMMDev requests, HGCM service calls, logging, and VBox status-code conversion. It is the transport and marshalling layer used by the core and other VirtualBox guest components.

## Important APIs/Data Structures

- `vbg_req_alloc()` allocates DMA32 request memory, initializes `struct vmmdev_request_header`, and fills request metadata.
- `vbg_req_perform()` submits a request by writing its physical address to the VMMDev request I/O port and returns the VBox status code from the request header.
- `vbg_hgcm_connect()`, `vbg_hgcm_disconnect()`, and `vbg_hgcm_call()` implement Host-Guest Communication Manager operations.
- `vbg_hgcm_call32()` converts compat 32-bit HGCM parameters to native parameters when `CONFIG_COMPAT` is enabled.
- Logging symbols `vbg_info()`, `vbg_warn()`, `vbg_err()`, and related variants write both to the VirtualBox debug port and kernel log.
- `vbg_status_code_to_errno()` maps known negative VBox statuses to Linux errno values.

## Control Flow

Simple VMMDev requests are allocated, submitted through `outl()` to `gdev->io_port + VMMDEV_PORT_OFF_REQUEST`, memory-barriered, read for `rc`, and freed. HGCM calls first validate parameter types, copy user linear buffers into bounce buffers as needed, calculate appended page-list storage, initialize a `struct vmmdev_hgcm_call`, submit it, and wait if the host returns `VINF_HGCM_ASYNC_EXECUTE`.

Async HGCM wait paths use `gdev->hgcm_wq` and inspect `VMMDEV_HGCM_REQ_DONE` under `event_spinlock`. On timeout or interruption, `hgcm_cancel_call()` uses a preallocated cancel request, falling back to the older cancel method if needed. Results and output buffers are copied back before buffers are freed, unless an uncancellable request must be leaked to avoid use-after-free.

## Dependencies

This file depends on Linux I/O port access, page allocation, vmalloc/page translation, user-copy, scatter/page-list style memory handling, spinlocks, mutexes through `struct vbg_dev`, and VirtualBox status constants from `linux/vbox_err.h`. It depends on VMMDev protocol definitions from `vboxguest_core.h` and `vmmdev.h`.

## Integration Points

- Used by `vboxguest_core.c` for all host requests and error conversion.
- Exported HGCM and status symbols are available to other VirtualBox guest modules.
- The logging helpers are used across the vboxguest driver and are exported.
- Request buffers allocated here are relied on by ioctl, timer, interrupt-adjacent, and workqueue paths.

## Risks

- `vbg_req_perform()` returns VBox status, not negative errno; callers must convert only at Linux API boundaries.
- HGCM parameter handling crosses user/kernel memory boundaries. Length limits, copy direction, bounce buffers, and page-list construction are critical.
- The cancellation path has a deliberate leak fallback if the host does not complete after cancellation failure. Freeing in that case would risk host DMA into freed memory.
- The compat copy-back loop uses converted arrays; index/pointer handling is easy to regress.
- Logging serializes access to the debug port with a spinlock and fixed 128-byte buffer.

## Test/Build Signals

Build signals include exported symbol resolution and compat-only compilation when `CONFIG_COMPAT` is enabled. Runtime signals include successful VMMDev request execution, HGCM calls with scalar and linear-address parameters, async call completion, timeout/cancel behavior, user output buffer copy-back, and sane errno conversion for known VBox errors.
