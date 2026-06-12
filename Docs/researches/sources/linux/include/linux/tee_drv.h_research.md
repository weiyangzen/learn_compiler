# Research: sources/linux/include/linux/tee_drv.h

## Purpose
Defines the public TEE subsystem API used by kernel TEE client drivers to open contexts, allocate shared memory, and invoke Trusted Applications.

## Important APIs/Data Structures
`struct tee_context` represents a client context. `struct tee_shm` models shared memory. `struct tee_param` and its union variants carry memrefs, user buffers, object references, and scalar values. Client APIs include context open/close/version, session open/close/system-session, function invocation, cancellation, kernel-buffer allocation/registration, fd registration, VA/PA lookup, and client-driver registration.

## Control Flow
Client drivers open a matching TEE context, allocate or register shared memory, build `tee_param` arrays, open a session, invoke commands, optionally cancel work, close the session, and close the context.

## Dependencies
The header depends on device core, kref, list infrastructure, module device tables, TEE UAPI, and kernel type definitions.

## Integration Points
TEE client bus drivers bind through `tee_client_driver`, `tee_client_device`, `tee_bus_type`, and `module_tee_client_driver()`. Provider internals from `tee_core.h` fill the actual operations.

## Risks
Shared-memory offsets and bounds must be validated before VA/PA access. Context release can be circular with shared-memory release, hence the `releasing` flag. Supplicant waiting behavior matters for non-blocking kernel clients.

## Test/Build Signals
Build client drivers against this API. Runtime tests should exercise context matching, shared-memory bounds checks, session lifecycle, invocation error returns, cancellation, and driver probe/remove/shutdown paths.
