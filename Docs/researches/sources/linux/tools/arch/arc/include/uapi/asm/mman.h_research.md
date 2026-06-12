# Research: sources/linux/tools/arch/arc/include/uapi/asm/mman.h

## Purpose
This ARC tools UAPI header supplies memory mapping constants by including the generic mman definitions and adding a compatibility `MAP_32BIT`.

## Important APIs/Data Structures
It includes `<uapi/asm-generic/mman.h>` and defines `MAP_32BIT` as `0`.

## Control Flow
No runtime flow exists; the header participates in preprocessing for tools builds.

## Dependencies
It depends on the generic UAPI mman header.

## Integration Points
Architecture-aware tools include this path when building for or decoding ARC UAPI behavior.

## Risks
`MAP_32BIT` is a no-op compatibility value here; tools must not infer x86-like behavior on ARC.

## Test/Build Signals
Successful inclusion in ARC tools builds and availability of generic mmap constants plus `MAP_32BIT` are the expected signals.
