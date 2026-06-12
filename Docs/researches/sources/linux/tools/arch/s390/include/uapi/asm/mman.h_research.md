# Research: sources/linux/tools/arch/s390/include/uapi/asm/mman.h

## Purpose
This tools UAPI shim imports generic memory mapping constants for s390 and defines `MAP_32BIT` as a compatibility no-op for perf.

## Important APIs/Data Structures
- Includes `<uapi/asm-generic/mman.h>`.
- Defines `MAP_32BIT` as `0`.

## Control Flow
There is no runtime flow. It is a preprocessing compatibility layer.

## Dependencies
It depends on the generic UAPI mman header.

## Integration Points
Perf and generic tools mmap code can compile against s390 include paths without special-casing `MAP_32BIT`.

## Risks
The zero definition is not an s390 low-address allocation feature. Consumers should treat it only as a compatibility placeholder.

## Test/Build Signals
Successful s390 tools builds and no missing `MAP_32BIT` errors are expected.
