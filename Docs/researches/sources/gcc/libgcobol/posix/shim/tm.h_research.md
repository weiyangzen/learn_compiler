# Research: sources/gcc/libgcobol/posix/shim/tm.h

## Purpose
`tm.h` declares the simplified `posix_tm` structure used as the COBOL-facing surrogate for libc `struct tm`.

## Important APIs/data structures
- `struct posix_tm` contains:
  - `tm_sec`, `tm_min`, `tm_hour`, `tm_mday`, `tm_mon`, `tm_year`, `tm_wday`, `tm_yday`, `tm_isdst`.
- All fields are plain `int`, mirroring the common core of `struct tm`.

## Control flow
There is no executable logic in this header. The structure is populated by `posix_localtime` in `localtime.cc`.

## Dependencies
- No includes; it relies on consumers to provide surrounding declarations if needed.

## Integration points
- Included by `sources/gcc/libgcobol/posix/shim/localtime.cc`.
- Must match whatever COBOL record definition receives broken-down time data from the shim.

## Risks
- This file assumes the nine classic `struct tm` fields are sufficient for the COBOL contract.
- Any COBOL copybook mismatch in field order, width, or signedness will break the interop silently until runtime.

## Test/build signals
- Effective validation comes from round-tripping known timestamps through `posix_localtime` and verifying each field in COBOL.
- Struct size checks in `localtime.cc` provide a basic ABI guard.
