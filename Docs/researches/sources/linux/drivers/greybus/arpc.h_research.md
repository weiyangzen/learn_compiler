# Research: sources/linux/drivers/greybus/arpc.h

## Purpose

This header defines APBridgeA RPC (ARPC) wire-format messages and request types for Greybus host-controller CPort management operations.

## Important APIs/Data Structures

- `enum arpc_result` defines result codes: success, no memory, invalid, timeout, and unknown error.
- `struct arpc_request_message` contains little-endian RPC ID, size, type, and flexible payload.
- `struct arpc_response_message` returns the request ID and result.
- Request type constants cover CPort connected, quiesce, clear, flush, and shutdown.
- Packed request payload structs encode CPort IDs, peer-space, timeout, and shutdown phase.

## Control Flow

- Host-controller code constructs an `arpc_request_message` with one of the request type constants and a matching packed payload.
- The remote endpoint returns an `arpc_response_message` with the same ID and an ARPC result.
- There are no functions in this header; it is a protocol contract.

## Dependencies

- Linux fixed-width types such as `__le16` and `__u8`.
- Consumers must include this header in code that sends or parses ARPC messages.

## Integration Points

- Greybus host-controller drivers use these structures to translate core CPort lifecycle operations into ARPC messages.
- The request types correspond conceptually to connection operations in `connection.c`, such as connected, quiesce, clear, flush, and shutdown.

## Risks

- All structs are packed wire formats; any field change breaks protocol compatibility.
- Little-endian fields must be converted correctly by callers.
- Flexible payload length must match the request type and declared size.

## Test/Build Signals

- Build coverage comes from host-controller code including this header.
- Protocol tests should verify encoded sizes and endianness for each request type.
- Runtime failures typically appear as ARPC timeout or invalid-result responses during CPort lifecycle operations.
