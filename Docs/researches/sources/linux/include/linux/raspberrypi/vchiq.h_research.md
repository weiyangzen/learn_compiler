# Research: sources/linux/include/linux/raspberrypi/vchiq.h

## Purpose
This header defines the public kernel-facing VCHIQ service API used by Raspberry Pi clients to communicate with the VideoCore firmware.

## Important APIs/data structures
`VCHIQ_MAKE_FOURCC()` builds service identifiers. `enum vchiq_reason` identifies callback reasons for service open/close, message availability, and bulk transfer completion or abort. `enum vchiq_bulk_mode` and `enum vchiq_service_option` describe transfer and service behavior. `struct vchiq_header`, `vchiq_element`, `vchiq_service_base`, `vchiq_completion_data_kernel`, and `vchiq_service_params_kernel` define messages, callbacks, userdata, and version negotiation. APIs cover initialization, shutdown, connect, service open/close/use/release, message queue/release/hold, kernel message queueing, bulk transmit/receive, userdata lookup, and peer version query.

## Control flow
A client initializes an instance from a state, connects, opens a FOURCC service with callback parameters, exchanges queued messages or bulk transfers, handles callbacks by reason code, releases messages, and finally closes services and shuts down.

## Dependencies
The header uses `__user` annotations and forward-declares `vchiq_instance` and `vchiq_state`. Full runtime state is defined in lower-level VCHIQ headers.

## Integration points
Kernel VCHIQ clients use this as the stable service API, while `vchiq_core.h` and platform code implement handles, shared slots, and bulk transport.

## Risks
Callbacks receive both kernel and user userdata pointers; consumers must preserve address-space boundaries. Message headers are opaque to applications except for size/data, so clients should not rely on `msgid` internals.

## Test/build signals
Signals include VCHIQ client module builds, service open/connect flows, message callback delivery, message release correctness, bulk transmit/receive completion and abort paths, and peer version negotiation.
