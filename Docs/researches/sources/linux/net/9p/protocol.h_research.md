# Research: sources/linux/net/9p/protocol.h

## Purpose
This private header declares the 9P protocol codec helpers used by the client implementation.

## Important APIs/data structures
- `p9_msg_buf_size()` estimates fcall buffer sizes.
- `p9pdu_vwritef()` and `p9pdu_readf()` encode/decode format-string fields.
- `p9pdu_prepare()`, `p9pdu_finalize()`, and `p9pdu_reset()` manage PDU framing.
- `pdu_read()` exposes raw reads from an fcall buffer.

## Control flow
There is no runtime logic in the header. It provides compile-time linkage between `client.c` and `protocol.c` for request preparation, response parsing, and low-level buffer access.

## Dependencies
The declarations assume `struct p9_client`, `struct p9_fcall`, and `enum p9_msg_t` are visible through included 9P headers in callers.

## Integration points
`client.c` includes this header directly. `protocol.c` implements the declarations. The functions are intentionally not all public exports; they are core-internal helpers.

## Risks
Callers must match the variadic format strings to argument types exactly because the compiler cannot validate them. Any prototype drift between this header and `protocol.c` would break the client build.

## Test/build signals
Build success of `client.o` and `protocol.o` is the primary signal. Runtime coverage comes from all 9P client operations because each request and response passes through this interface.
