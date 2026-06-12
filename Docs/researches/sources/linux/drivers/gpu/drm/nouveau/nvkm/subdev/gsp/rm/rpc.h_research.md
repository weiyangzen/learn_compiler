# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rpc.h

## Purpose
Declares shared GSP RM RPC helper APIs for polling, receiving asynchronous messages, registering message notifications, and translating RM status codes to Linux errno values.

## Important APIs/Data Structures
Exports the `to_payload_hdr` macro and declarations for `r535_gsp_rpc_poll`, `r535_gsp_msg_recv`, `r535_gsp_msg_ntfy_add`, and `r535_rpc_status_to_errno`.

## Control Flow
Version-specific code sends an RPC through lower GSP helpers, uses polling for completion when needed, receives message payloads from the message queue, dispatches notifications, and converts firmware status to kernel errors.

## Dependencies
Depends on `rm.h` and the GSP firmware RPC payload type available through the included RM/GSP headers.

## Integration Points
Used by R570 `gsp.c` and shared R535/R570 RM implementations wherever firmware RPC transport details should stay centralized.

## Risks
The payload-header macro relies on structure layout. Notification registration with a `NULL` callback is used for suppression, so caller intent must be clear. Status translation errors hide firmware failures behind misleading Linux errors.

## Test/Build Signals
Build signals are function declarations matching their definitions. Runtime signals are no RPC timeouts, correctly received messages, and useful errno propagation on RM failures.
