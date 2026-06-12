# Research: sources/linux/include/linux/sunrpc/xdrgen/_defs.h

## Purpose
Defines shared generated-XDR typedefs and size constants used by generated protocol definition headers.

## Important APIs/data structures
`TRUE`, `FALSE`, generated `string` and `opaque` pointer/length structs, and size constants such as `XDR_int`, `XDR_hyper`, and `XDR_unsigned_hyper` are the exposed definitions.

## Control flow
There is no runtime flow; generated headers include these definitions to type variable-length data and compute encoded sizes in XDR units.

## Dependencies
Depends on kernel `bool`, integer, and pointer types supplied by includers.

## Integration points
Used by `xdrgen/_builtins.h` and generated NFS/NLM protocol headers.

## Risks
These aliases are generator ABI. Changing struct layout or size constants breaks generated encoder/decoder assumptions.

## Test/build signals
Generated header builds and encoded-size assertions in generated protocol code are the relevant signals.
