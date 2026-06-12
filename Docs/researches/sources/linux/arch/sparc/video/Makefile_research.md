# Research: sources/linux/arch/sparc/video/Makefile

## Purpose
Adds the shared SPARC video helper object to the architecture build.

## Important APIs/Data Structures
- Kbuild entry: `video-common.o` in `obj-y`.

## Control Flow
- Declarative only: always builds the common helper object for SPARC video support.

## Dependencies
- Depends on Kbuild's arch video directory being included in the SPARC build.

## Integration Points
- Connects `video-common.c` to the SPARC architecture object graph.

## Risks
- Minimal, but removing the object would strand any users of the exported helper symbol.

## Test/Build Signals
- Build signal is successful compilation and linkage of `video-common.o`.
