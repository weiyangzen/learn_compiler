# Research: sources/linux/arch/hexagon/lib/Makefile

## Purpose
This Makefile declares the architecture-specific library objects that Hexagon adds to the kernel build. It is the build map for optimized memory, checksum, and compiler-runtime arithmetic helpers.

## Important APIs/Data Structures
The key Kbuild declaration is `obj-y = checksum.o memcpy.o memset.o memcpy_likely_aligned.o ...`, which includes the checksum implementation and the signed/unsigned divide and modulo helpers. The file has no runtime APIs of its own beyond these object selections.

## Control Flow
There is no runtime flow. Kbuild expansion determines which assembly and C helpers are linked into the architecture library.

## Dependencies
It depends on the standard Kbuild object-list mechanism and on the corresponding implementation files existing with matching symbol names. Some of those symbols are later exported for modules by `kernel/hexagon_ksyms.c`.

## Integration Points
This file integrates Hexagon-optimized `memcpy`, `memset`, checksum, and arithmetic helpers into the broader kernel and module build. Generic code and architecture code both consume these implementations transparently through normal symbol resolution.

## Risks
Dropping an object here can cause link failures or unexpected fallback to slower generic implementations if available. Because low-level runtime helpers are often assumed to exist, Makefile mistakes can have architecture-wide effects.

## Test/Build Signals
The direct signal is successful compile and link of the Hexagon lib objects. Module builds and any consumers of division or memory helper symbols provide additional coverage.
