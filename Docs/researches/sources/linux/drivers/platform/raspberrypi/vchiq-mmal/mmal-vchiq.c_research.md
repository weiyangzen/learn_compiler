# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-vchiq.c

## Purpose
`mmal-vchiq.c` implements the MMAL transport over Raspberry Pi VCHIQ. It translates the public MMAL component/port API into serialized `struct mmal_msg` requests, manages synchronous replies and asynchronous buffer returns, and owns the VCHIQ service instance lifecycle.

## Important APIs and Data Structures
- `struct vchiq_mmal_instance` stores the VCHIQ service handle, serialization mutex, context `idr`, component array, ordered bulk workqueue, and VCHIQ instance.
- `struct mmal_msg_context` maps a message context handle to either synchronous reply state or bulk buffer state.
- Context helpers `get_msg_context()`, `lookup_msg_context()`, and `release_msg_context()` allocate, map, find, and free IDR-backed contexts.
- Transport entry points include `vchiq_mmal_init()`, `vchiq_mmal_finalise()`, `vchiq_mmal_component_init()`, port operations, parameter operations, tunnel connection, and buffer init/submit/cleanup.
- Internal helpers include `send_synchronous_mmal_msg()`, `port_info_get()`, `port_info_set()`, `create_component()`, `port_action_port()`, `port_action_handle()`, `bulk_receive()`, `inline_receive()`, and VCHIQ callbacks.

## Control Flow
Initialization calls `vchiq_initialise()`, `vchiq_connect()`, creates a context map and ordered workqueue, then opens the `mmal` VCHIQ service with `mmal_service_callback()`. Synchronous operations allocate a message context, queue a kernel message, wait up to `SYNC_MSG_TIMEOUT`, and match replies by `h.context`. Component initialization creates the VideoCore component, then queries control/input/output/clock port info into local port structures.

For buffer flow, callers initialize each `mmal_buffer` with a context, submit it to a port, and either queue it locally if the port is disabled or send `MMAL_MSG_TYPE_BUFFER_FROM_HOST` to VideoCore. `MMAL_MSG_TYPE_BUFFER_TO_HOST` replies locate the context from `drvbuf.client_context`, copy short inline payloads or queue VCHIQ bulk receives, then schedule work to invoke the port callback outside the VCHIQ delivery path.

## Dependencies
- Kernel primitives: mutexes, completions, IDR, workqueues, atomics, spinlocks, memory allocation, and module exports.
- Raspberry Pi VCHIQ APIs from `<linux/raspberrypi/vchiq.h>` and `<linux/raspberrypi/vchiq_arm.h>`.
- Media buffer support via `<media/videobuf2-vmalloc.h>`.
- Local MMAL wire headers `mmal-common.h`, `mmal-vchiq.h`, and `mmal-msg.h`.

## Integration Points
- Exports MMAL API symbols for camera/video drivers.
- Consumes the wire structures from `mmal-msg.h` and local state from `mmal-vchiq.h`.
- Integrates with VCHIQ service callbacks for messages, bulk receive completion, bulk abort, and service close.
- Module metadata identifies the BCM2835 MMAL VCHIQ interface.

## Risks
- The synchronous context is released before the received VCHIQ message is released; the code depends on the caller promptly releasing `rmsg_handle`.
- Timeout handling notes a possible late reply after context release.
- `vchiq_mmal_submit_buffer()` returns zero even after queueing on disabled ports and ignores non-`-EINVAL` errors from `buffer_from_host()`.
- Bulk receive truncates if firmware sends more than the host buffer can hold; comments question how remaining data should be handled.
- Port count loops rely on firmware-reported counts fitting fixed arrays from `mmal-vchiq.h`.
- Wire layout is sensitive enough that `BUILD_BUG_ON()` checks are required during initialization.

## Test and Build Signals
- `vchiq_mmal_init()` has `BUILD_BUG_ON()` checks for message header size, total message size, and MMAL port size.
- Building this module validates VCHIQ, MMAL, and media dependencies.
- Runtime smoke signals include VCHIQ service open, MMAL version query, component create, port info get/set, and successful buffer callback paths for inline and bulk payloads.
