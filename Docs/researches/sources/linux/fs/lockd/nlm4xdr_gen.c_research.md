# Research: sources/linux/fs/lockd/nlm4xdr_gen.c

## Purpose
`nlm4xdr_gen.c` is generated server-side XDR support for NLMv4. It decodes incoming NLMv4 service arguments and encodes service replies using generated helpers derived from the protocol description.

## Important APIs/Data Structures
The exported functions are `nlm4_svc_decode_void()`, `nlm4_svc_decode_nlm4_testargs()`, `nlm4_svc_decode_nlm4_lockargs()`, `nlm4_svc_decode_nlm4_cancargs()`, `nlm4_svc_decode_nlm4_unlockargs()`, `nlm4_svc_decode_nlm4_testres()`, `nlm4_svc_decode_nlm4_res()`, `nlm4_svc_decode_nlm4_notifyargs()`, `nlm4_svc_decode_nlm4_shareargs()`, `nlm4_svc_decode_nlm4_notify()`, `nlm4_svc_encode_void()`, `nlm4_svc_encode_nlm4_testres()`, `nlm4_svc_encode_nlm4_res()`, and `nlm4_svc_encode_nlm4_shareres()`.

The helpers operate on service request payload structures such as `struct nlm_args`, `struct nlm_res`, and generated/public NLMv4 protocol fields.

## Control Flow
Each public decode function pulls the expected wire fields from an `xdr_stream` into the service request argument storage, returning false on malformed input. Each public encode function writes reply fields from result structures into the stream. Numerous static `__maybe_unused` helpers handle primitive fields and nested structures; the generated top-level functions compose them in protocol order.

## Dependencies
The file depends on SUNRPC service XDR APIs, generated declarations in `nlm4xdr_gen.h`, lockd protocol structs from local headers, and generated definitions from the kernel's xdrgen workflow. It is compiled only with `CONFIG_LOCKD_V4`.

## Integration Points
Server NLMv4 procedure tables outside this subset reference these decode/encode functions. The Makefile documents that this file is regenerated from `Documentation/sunrpc/xdr/nlm4.x` with `xdrgen`.

## Risks
This is generated code and manual edits risk being lost or diverging from the protocol definition. Decode failures must be conservative for malformed network data. The generated layout must match server dispatch structures; mismatched struct fields would produce silent protocol corruption.

## Test/Build Signals
Signals include `CONFIG_LOCKD_V4` builds, NLMv4 server interoperability, malformed RPC decode rejection, and comparing regenerated output from `make xdrgen` against the checked-in file.
