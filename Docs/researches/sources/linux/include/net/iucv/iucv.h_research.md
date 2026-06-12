# Research: sources/linux/include/net/iucv/iucv.h

## Purpose
This header declares the base s390 IUCV interface for registering handlers, establishing communication paths, and sending/receiving/replying to IUCV messages. It is the lower-level CP service contract used by AF_IUCV and other IUCV users.

## Important APIs and Data Structures
IUCV option flags include `IUCV_IPRMDATA`, `IUCV_IPQUSCE`, `IUCV_IPBUFLST`, `IUCV_IPPRTY`, `IUCV_IPANSLST`, `IUCV_IPSYNC`, and `IUCV_IPLOCAL`. `struct iucv_array` describes 31-bit DMA-addressed buffer-list entries. `struct iucv_path` stores path ID, message limit, flags, handler, private data, and list linkage. `struct iucv_message` stores message ID, audit/class/tag, length, reply size, inline rmmsg data, and flags.

`struct iucv_handler` is the callback vector for path pending/complete/severed/quiesced/resumed and message pending/complete interrupts. `struct iucv_interface` mirrors the exported operation set for modular users through `iucv_if`. Main APIs include `iucv_register()`, `iucv_unregister()`, `iucv_path_alloc()`, `iucv_path_accept()`, `iucv_path_connect()`, `iucv_path_quiesce()`, `iucv_path_resume()`, `iucv_path_sever()`, message send/receive/reply/reject/purge functions, and `iucv_alloc_device()`.

## Control Flow
Users register an `iucv_handler`, allocate a path, and either accept a pending path in `path_pending()` or initiate a connection with `iucv_path_connect()`. Once complete, message interrupts drive `message_pending()` or `message_complete()` callbacks, and the handler uses receive, reply, reject, purge, send, or send2way APIs. Quiesce/resume/sever callbacks manage path flow control and teardown.

## Dependencies
The header depends on Linux types, slab allocation, s390 DMA types, s390 debug support, device/bus infrastructure, list heads, and CP/IUCV firmware semantics. Return codes can be CP positive codes or Linux negative errors.

## Integration Points
AF_IUCV sockets, s390 drivers, IUCV bus devices, and any module using `iucv_if` consume this API. `iucv_bus` and `iucv_alloc_device()` integrate IUCV services with the Linux device model.

## Risks
Callbacks are interrupt-driven and path ownership is established by returning success from `path_pending()`, so handler ordering and return values affect routing of pending paths. Buffer-list flags require correctly formatted `struct iucv_array` memory. Positive CP return codes are not Linux errors; callers must interpret them using IUCV documentation. Path free must happen after severing and after callbacks can no longer reference the path.

## Test and Build Signals
Signals include s390 IUCV builds, handler registration/unregistration, path connect/accept/sever/quiesce/resume sequences, one-way and two-way message exchange, buffer-list sends/receives, priority and parameter-data messages, and device allocation on the IUCV bus.
