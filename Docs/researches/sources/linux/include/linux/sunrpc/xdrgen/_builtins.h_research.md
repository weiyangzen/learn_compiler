# Research: sources/linux/include/linux/sunrpc/xdrgen/_builtins.h

## Purpose
Provides inline generated-XDR primitive encoders and decoders for RFC 4506 built-in and common de facto scalar/string/opaque types.

## Important APIs/data structures
`xdrgen_decode/encode_void`, bool, signed/unsigned short, int, long, hyper, unsigned hyper, string, and opaque helpers are the main APIs, all operating on `struct xdr_stream` and generated typedefs.

## Control flow
Each decoder calls `xdr_inline_decode()` or stream scalar helpers, validates max lengths where applicable, and fills generated pointer/length records. Each encoder reserves XDR space, writes big-endian values, and enforces max lengths before copying data.

## Dependencies
Depends on SUNRPC XDR streams, XDR constants, generated `_defs.h` types through includers, byte-order helpers, and unaligned 64-bit access.

## Integration points
Used by generated protocol headers and encoders/decoders such as NFSv4.1 and NLMv4 generated XDR code.

## Risks
Pointer-returning decoders expose storage inside the XDR stream and must be consumed before the buffer changes. Max-length checks and 4-byte padding must match generated size macros.

## Test/build signals
Generated XDR compile tests, protocol encode/decode round trips, malformed length rejection, and cross-endian builds are useful signals.
