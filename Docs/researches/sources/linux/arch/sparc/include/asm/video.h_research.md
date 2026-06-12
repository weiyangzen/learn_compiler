# Research: sources/linux/arch/sparc/include/asm/video.h

## Purpose
SPARC video/framebuffer helpers, especially IO-memory copy wrappers and framebuffer page protections.

## Important APIs/Data Structures
- Key macros/constants: `pgprot_framebuffer`, `video_is_primary_device`, `fb_memcpy_fromio`, `fb_memcpy_toio`, `fb_memset`.
- Exported or inline entry points: `video_is_primary_device`, `sbus_memcpy_fromio`, `sbus_memcpy_toio`, `sbus_memset_io`.
- Important data structures/types: `device`.

## Control Flow
Control flow is almost entirely inherited from the generic header being included. This file exists so SPARC can opt into that flow while still reserving space for local constants or overrides.

## Dependencies
- Direct includes: `<linux/io.h>`, `<linux/types.h>`, `<asm/page.h>`, `<asm-generic/video.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.

## Integration Points
It bridges SPARC bus-IO primitives to the generic framebuffer helpers and driver-facing `video_is_primary_device` queries.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface.
