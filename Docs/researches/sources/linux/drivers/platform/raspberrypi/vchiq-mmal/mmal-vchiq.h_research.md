# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-vchiq.h

## Purpose
`mmal-vchiq.h` exposes the host-side MMAL-over-VCHIQ API used by Raspberry Pi multimedia drivers. It defines local component and port state and declares lifecycle, format, parameter, tunnel, and buffer submission operations.

## Important APIs and Data Structures
- `MAX_PORT_COUNT` caps local per-component input/output/clock arrays at four ports.
- `MMAL_FORMAT_EXTRADATA_MAX_SIZE` limits format extradata to 128 bytes.
- `enum vchiq_mmal_es_type` classifies elementary stream types.
- `struct vchiq_mmal_port_buffer` stores buffer count, size, and alignment.
- `struct vchiq_mmal_port` caches firmware handles, type/index, component ownership, connected peer, buffer requirements, local stream format, callback, buffer list, lock, and VPU buffer counter.
- `struct vchiq_mmal_component` stores VideoCore component handle, port counts, control port, fixed port arrays, and client component index.
- Exported functions cover instance init/finalise, component init/finalise/enable/disable, port enable/disable, parameter set/get, format set, tunnel connect, version query, buffer submission, and buffer context setup/cleanup.

## Control Flow
The API expects an instance from `vchiq_mmal_init()`, components from `vchiq_mmal_component_init()`, then port configuration and enablement before buffers are submitted. Buffer callbacks are registered when enabling a port and invoked asynchronously when VideoCore returns a buffer. Components and the instance are finalized in reverse order.

## Dependencies
- Includes `mmal-common.h` and `mmal-msg-format.h`.
- Forward-declares `struct vchiq_mmal_instance` and `struct device`.
- Uses Linux list, spinlock, atomic, and fixed-width integer types through included/common kernel headers.

## Integration Points
- Implemented by `mmal-vchiq.c`.
- Used by higher-level Raspberry Pi multimedia drivers to manage MMAL components without directly constructing wire messages.
- `struct mmal_buffer` carries a `msg_context` allocated by `mmal_vchi_buffer_init()` and released by `mmal_vchi_buffer_cleanup()`.

## Risks
- `MAX_PORT_COUNT` must cover firmware-reported port counts; `mmal-vchiq.c` loops over returned counts into these arrays, so excessive counts would be dangerous if not constrained elsewhere.
- The callback and buffer list fields require correct locking and lifetime management by callers.
- `cb_ctx` is present but not used by the listed implementation, which can mislead new integrations.
- Port/component state caches can become stale if firmware operations fail midway.

## Test and Build Signals
- Successful compile of clients validates exported prototypes and structure visibility.
- Module symbol use can be checked by building the Raspberry Pi MMAL stack.
- Runtime signals include instance open, version query, component create, port format negotiation, and buffer callback delivery.
