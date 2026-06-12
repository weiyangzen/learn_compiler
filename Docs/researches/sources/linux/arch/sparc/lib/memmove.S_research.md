# Research: sources/linux/arch/sparc/lib/memmove.S

## Purpose
Simpler SPARC64 `memmove` implementation that explicitly avoids the cache-initializing-store hazards of some memcpy fast paths.

## Important APIs/Data Structures
- Public entry point: `memmove`.
- Important internal contract: when forward copying is safe it still does not blindly tail-call the most aggressive memcpy path.

## Control Flow
The function returns immediately for zero length, checks whether the ranges overlap, and if they do it copies backwards byte-by-byte from the end. For safe forward copies it either jumps into `memcpy` when the ranges are well separated or uses its own forward word/byte loops to avoid block-init-store clobbering when the regions are close.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h` and the local `memcpy` symbol. Build-visible context: `lib-$(CONFIG_SPARC64) += copy_in_user.o memmove.o`

## Integration Points
This is the overlap-safe memory move primitive for SPARC64 callers.

## Risks
The file exists specifically because some memcpy fast paths are too aggressive for nearby overlapping regions, so any future attempt to 'simplify' it back to a memcpy wrapper would reintroduce the documented hazard.

## Test/Build Signals
The source is 62 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
