# Research: sources/linux/include/linux/byteorder/big_endian.h

## Purpose
Selects the big-endian UAPI byteorder implementation and attaches the generic byteorder helper layer.

## Important APIs/Data Structures
This header directly exposes the conversion macros from `uapi/linux/byteorder/big_endian.h` and then `linux/byteorder/generic.h`.

## Control Flow
There is no runtime control flow. A preprocessor warning is emitted if `CONFIG_CPU_BIG_ENDIAN` is not set while including this big-endian header.

## Dependencies
Depends on the UAPI big-endian header and the generic kernel byteorder header.

## Integration Points
Selected by architecture byteorder plumbing for big-endian builds and then used by networking, storage, and protocol code requiring endian annotations and conversions.

## Risks
An inconsistent endian configuration can compile with warnings but produce incorrect conversion semantics if the include path is wrong.

## Test/Build Signals
Architecture builds validate that the correct endian header is selected. Conversion tests should compare constant and runtime conversions on big-endian targets.
