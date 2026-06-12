# Research: sources/linux/arch/s390/boot/uv.h

## Purpose
This header is the small internal contract for the boot UV helper layer. It isolates startup.c and other boot files from the implementation details in uv.c.

## Important APIs/Data Structures
It declares adjust_to_uv_max, sanitize_prot_virt_host, and uv_query_info. There are no local data structures, macros, or inline helpers beyond the include guard.

## Control Flow
The file itself has no runtime logic. Its role is compile-time coordination of the boot UV API surface.

## Dependencies
It depends only on the corresponding implementation in uv.c and whatever boot files include it. Because the surface is small, consistency matters more than local complexity.

## Integration Points
startup.c includes this header to drive UV discovery and layout sanitization, and other boot components rely on the preserved globals that uv.c fills behind this interface.

## Risks
The main risk is declaration drift if uv.c changes signatures or semantics. Since this header intentionally hides implementation details, misuse tends to show up only as integration breakage at compile or boot time.

## Test/Build Signals
Compile success of uv.c and startup.c is the primary signal. Functional validation comes from protected-virtualization paths in boot behaving correctly when the implementation behind these declarations is exercised.
