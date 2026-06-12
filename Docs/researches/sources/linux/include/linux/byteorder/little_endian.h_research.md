# Research: sources/linux/include/linux/byteorder/little_endian.h

## Purpose
Selects the little-endian UAPI byteorder implementation and attaches the generic byteorder helper layer.

## Important APIs/Data Structures
This header exposes macros from `uapi/linux/byteorder/little_endian.h` and then includes `linux/byteorder/generic.h`.

## Control Flow
There is no runtime control flow. A preprocessor warning is emitted if `CONFIG_CPU_BIG_ENDIAN` is set while including this little-endian header.

## Dependencies
Depends on the UAPI little-endian header and generic byteorder helper header.

## Integration Points
Selected by architecture byteorder plumbing for little-endian builds and used by fixed-endian kernel data handling.

## Risks
Incorrect endian include selection produces wrong conversions. The warning helps detect inconsistent configuration but does not by itself stop compilation.

## Test/Build Signals
Little-endian architecture builds validate selection. Conversion tests should cover constant, runtime, pointer, and in-place forms.
