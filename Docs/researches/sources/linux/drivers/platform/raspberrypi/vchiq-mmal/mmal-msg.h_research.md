# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg.h

## Purpose
`mmal-msg.h` defines the serialized MMAL control protocol messages exchanged between the host driver and VideoCore over VCHIQ. It is a wire-format header: the comments explicitly warn that the structures are mapped directly onto received message data and assume 32-bit pointer-sized fields and no unexpected padding.

## Important APIs and Data Structures
- `VC_MMAL_VER`, `VC_MMAL_MIN_VER`, `MMAL_MSG_MAX_SIZE`, and `MMAL_MSG_MAX_PAYLOAD` define protocol version compatibility and the 512-byte control-message envelope.
- `enum mmal_msg_type` enumerates command/reply/event message IDs such as component create/destroy, port info get/set, port action, buffer transfer, parameter get/set, and event delivery.
- `struct mmal_msg_header` is the common header with magic, type, control service handle, context, status, and padding.
- Component messages include create/destroy/enable/disable request and reply structures, carrying VideoCore component handles and port counts.
- Port messages include info get/set structures with `struct mmal_port`, `struct mmal_es_format`, `union mmal_es_specific_format`, and `extradata`.
- Buffer-transfer structures include `struct mmal_driver_buffer`, `struct mmal_buffer_header`, `struct mmal_msg_buffer_from_host`, and MMAL buffer flag definitions.
- Parameter and event messages use fixed spaces: `MMAL_WORKER_PORT_PARAMETER_SPACE` and `MMAL_WORKER_EVENT_SPACE`.
- `struct mmal_msg` is the top-level serialized message with a header and payload union.

## Control Flow
This header does not execute control flow. It defines the protocol layout consumed by `mmal-vchiq.c`: callers fill `struct mmal_msg`, set `h.type`, serialize the exact header plus payload length, and interpret replies by checking `h.type` and reading the matching union member. Buffer messages carry driver context handles in `drvbuf.client_context`, allowing asynchronous reply dispatch back to an allocated host context.

## Dependencies
- Includes `mmal-msg-common.h`, `mmal-msg-format.h`, `mmal-msg-port.h`, and `mmal-vchiq.h`.
- Uses Linux integer types and `BIT()` via included kernel headers.
- Depends on `MMAL_FORMAT_EXTRADATA_MAX_SIZE` from `mmal-vchiq.h`.

## Integration Points
- `mmal-vchiq.c` constructs these messages for component, port, parameter, version, and buffer operations.
- `vchiq_mmal_init()` performs build-time layout checks for `struct mmal_msg_header`, `struct mmal_msg`, and `struct mmal_port`, making this file part of the ABI boundary.
- Buffer flags propagate into `struct mmal_buffer` completion metadata in the VCHIQ implementation.

## Risks
- Wire ABI fragility is the main risk: padding, enum size assumptions, or field reordering can break VideoCore communication.
- `MMAL_WORKER_PORT_PARAMETER_SPACE` and `MMAL_WORKER_EVENT_SPACE` cap payload sizes; callers must avoid overrun or truncation.
- Several reply structures contain status fields in addition to the header status, so incorrect interpretation can lose real MMAL errors.
- Embedded 32-bit pointer-like fields limit portability assumptions for direct device-side interpretation.

## Test and Build Signals
- Compile-time `BUILD_BUG_ON()` checks in `mmal-vchiq.c` validate key struct sizes.
- A build of the Raspberry Pi VCHIQ MMAL driver exercises include consistency and protocol structure sizes.
- Runtime signals would include successful `MMAL_MSG_TYPE_GET_VERSION`, component creation, and buffer callbacks over VCHIQ.
