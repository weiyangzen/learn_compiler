# Research: sources/linux/drivers/misc/fastrpc.c

## Purpose

This file implements Qualcomm FastRPC, a miscdevice and rpmsg-based transport that lets user space invoke methods in DSP protection domains. It manages per-open sessions, DMA buffers, dma-buf mappings, RPC payload construction, DSP process creation/attach, memory map/unmap requests, and rpmsg response handling.

## Important APIs/Data Structures

- `struct fastrpc_channel_ctx` represents one DSP channel/domain, including rpmsg device, sessions, users, context IDR, VM permissions, secure-device state, remote heap, and cached DSP attributes.
- `struct fastrpc_device` wraps a miscdevice for secure or non-secure access to a channel.
- `struct fastrpc_user` is per-open state with maps, pending invokes, mmaps, session, init memory, client ID, and locks.
- `struct fastrpc_invoke_ctx` tracks a single in-flight RPC: scalars, buffers, maps, completion, rpmsg message, payload buffer, and reference count.
- `struct fastrpc_buf` owns coherent DMA memory and can be exported as a dma-buf.
- `struct fastrpc_map` tracks an imported dma-buf mapping, optional secure assignment, DSP remote address, and refcount.
- `fastrpc_fops` exposes `.open`, `.release`, and ioctl handlers.
- `fastrpc_dma_buf_ops` supports attach/detach/map/unmap/mmap/vmap/release for allocated FastRPC DMA buffers.

## Control Flow

- Module init registers a compute-callback platform driver and an rpmsg driver.
- `fastrpc_rpmsg_probe()` parses the DSP domain label, SoC data, optional reserved memory, VMIDs, and secure-domain state, then registers one or two miscdevices such as `fastrpc-cdsp` and `fastrpc-cdsp-secure`.
- Child compute-callback devices bind through `fastrpc_cb_probe()`, adding session contexts and configuring DMA masks.
- `fastrpc_device_open()` allocates a `fastrpc_user`, takes a channel reference, allocates an available session, and links the user into the channel.
- `fastrpc_device_ioctl()` dispatches invocation, attach, process creation, DMA allocation, mmap/munmap, mem-map/mem-unmap, and DSP-info commands.
- `fastrpc_internal_invoke()` allocates an invoke context, builds metadata/payload through `fastrpc_get_args()`, sends an rpmsg, waits for completion, copies output data back through `fastrpc_put_args()`, and releases the context on normal completion.
- `fastrpc_rpmsg_callback()` decodes the context ID from the DSP response, finds the pending context in the IDR, stores the return value, completes the waiter, and schedules deferred context put work.
- Release tears down the DSP process, pending contexts, DMA maps, mmaps, session use, channel reference, and per-open locks.

## Dependencies

- rpmsg for DSP transport and platform devices for compute callback nodes.
- Linux miscdevice and UAPI definitions from `<uapi/misc/fastrpc.h>`.
- DMA coherent allocation, dma-buf import/export, scatterlist mapping, and DMA reservation.
- Qualcomm SCM APIs for secure memory assignment to VMIDs.
- Device tree parsing, reserved-memory setup, and OF platform population.
- IDR, kref, completions, spinlocks, mutexes, workqueues, and user-copy helpers.

## Integration Points

- User space opens FastRPC miscdevices and issues `FASTRPC_IOCTL_*` commands.
- DSP firmware communicates over rpmsg and returns `struct fastrpc_invoke_rsp` messages.
- DMA-buf FDs supplied by user space are imported and mapped for DSP access; FastRPC can also allocate DMA buffers and export FDs to user space.
- Device tree labels select `adsp`, `mdsp`, `sdsp`, `cdsp`, or `gdsp`; VMID properties enable secure memory assignment.
- Compute callback child nodes define sessions and optional SIDs used in consolidated IOVA addresses.

## Risks

- The invoke path has many shared lifetime objects: user state, channel state, dma-buf maps, coherent payloads, IDR contexts, and rpmsg completions. Reference count mistakes can leak mappings or free active contexts.
- Interrupted user invokes leave mmaps on `invoke_interrupted_mmaps`, requiring careful cleanup during rpmsg remove.
- Secure-map and remote-heap paths depend on correct SCM assignment and reassignment; failure paths must restore HLOS permissions.
- User-provided scalars, pointers, file descriptors, lengths, offsets, and attributes drive payload layout and DMA mapping, so bounds and copy checks are security-critical.
- Session rejection depends on secure vs non-secure miscdevice state and unsigned PD support; misclassification could permit offload to the wrong PD type.
- Several operations rely on the rpmsg endpoint staying valid; removal completes pending users with `-EPIPE`, but races around new ioctls still need the `rpdev` checks.

## Test/Build Signals

- Build signal: requires rpmsg, miscdevice, DMA-buf, OF, reserved memory, and Qualcomm SCM symbols; the module imports the DMA_BUF namespace.
- Probe signal: rpmsg probe creates domain-named miscdevices and compute callback probe creates valid sessions.
- Runtime signal: `FASTRPC_IOCTL_INIT_ATTACH`, process create, invoke, DMA allocation, mmap/munmap, mem-map/mem-unmap, and DSP-info ioctls exercise separate paths.
- Error signal: domain label parsing, missing sessions, failed DMA masks, unsupported DSP attributes, invalid map lengths, rejected secure sessions, and rpmsg removal should all produce controlled errno returns.
- Teardown signal: closing a device with active maps and pending contexts should free maps, coherent buffers, and sessions without dangling channel references.
