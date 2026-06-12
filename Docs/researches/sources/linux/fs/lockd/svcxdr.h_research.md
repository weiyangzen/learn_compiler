# Research: sources/linux/fs/lockd/svcxdr.h

## Purpose
`svcxdr.h` contains small inline encode/decode helpers for basic NLM XDR data types used by lockd service-side XDR code. It centralizes bounds checking for statuses, strings, cookies, and owner net objects.

## Important APIs/Data Structures
The key helpers are `svcxdr_decode_stats()`, `svcxdr_encode_stats()`, `svcxdr_decode_string()`, `svcxdr_decode_cookie()`, `svcxdr_encode_cookie()`, `svcxdr_decode_owner()`, and `svcxdr_encode_owner()`. They operate on `struct xdr_stream`, `struct nlm_cookie`, and `struct xdr_netobj`.

The file relies on constants defined elsewhere, especially `NLM_MAXSTRLEN`, `NLM_MAXCOOKIELEN`, and `XDR_MAX_NETOBJ`.

## Control Flow
Decoders first read a length or unit using `xdr_stream_decode_u32()` or `xdr_inline_decode()`, reject values beyond protocol/local limits, then return pointers into the XDR stream or copy bounded bytes into fixed storage. `svcxdr_decode_cookie()` treats zero-length cookies specially by synthesizing a four-byte zero cookie for HPUX compatibility.

Encoders reserve space or call `xdr_stream_encode_opaque()` and fail on reservation/limit errors. Status encoding is a single XDR unit copy of a big-endian status value.

## Dependencies
This header depends on SUNRPC XDR stream APIs and NLM structures from including translation units, primarily `xdr.c`. It is included after `lockd.h`/`xdr.h` have supplied constants and `struct nlm_cookie`.

## Integration Points
`xdr.c` uses these helpers to implement NLMv1/v3 service decode and encode routines. The generated NLMv4 path does not primarily use this header, but the same cookie/status semantics remain relevant to common lockd logic. The decoded string and owner pointers feed directly into `nlm_lock` fields used by host lookup and lockowner matching.

## Risks
Decoded strings and owner objects point into the RPC receive buffer, not separately allocated memory, so callers must not retain them beyond request lifetime unless copied. Cookie truncation is not attempted; overlong cookies fail decoding. The zero-length-cookie compatibility path may make distinct empty cookies indistinguishable, which is intentional but relevant for GRANTED_RES matching.

## Test/Build Signals
Build signals are inline helper compatibility with `xdr.c` and no duplicate symbol output. Runtime/XDR tests should include overlong strings, overlong owner objects, max-length and zero-length cookies, short/truncated XDR streams, and round-trip status/cookie encoding. Bad decode should produce RPC garbage-args behavior through `nlmsvc_dispatch()`.
