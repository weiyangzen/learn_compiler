# Research: sources/linux/fs/lockd/nlm4xdr_gen.h

## Purpose
`nlm4xdr_gen.h` is the generated declaration header for server-side NLMv4 XDR encode/decode functions.

## Important APIs/Data Structures
It declares decode functions for void, test, lock, cancel, unlock, test result, generic result, notify args, share args, and notify payloads. It declares encode functions for void, test result, generic result, and share result. All functions take `struct svc_rqst *` and `struct xdr_stream *`.

## Control Flow
The header has no runtime control flow. It provides prototypes used by NLMv4 service dispatch code and implemented by `nlm4xdr_gen.c`.

## Dependencies
It depends on SUNRPC service request and XDR stream types from included kernel headers in implementation users. It is generated from `Documentation/sunrpc/xdr/nlm4.x`.

## Integration Points
`nlm4xdr_gen.c` implements these declarations. NLMv4 server procedure tables outside this subset bind them to RPC procedure numbers. The Makefile includes the generated C file when `CONFIG_LOCKD_V4` is enabled.

## Risks
Generated prototypes must stay synchronized with implementation and server dispatch tables. Manual edits can be overwritten by regeneration. Signature drift would be caught at build time but semantic field-order drift would need protocol tests.

## Test/Build Signals
Signals are compile-time references from NLMv4 server code and regeneration consistency through the Makefile's `xdrgen` target.
