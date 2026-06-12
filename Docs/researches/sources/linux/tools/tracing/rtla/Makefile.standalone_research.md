# Research: sources/linux/tools/tracing/rtla/Makefile.standalone

## Purpose
This Makefile supports deprecated standalone compilation of RTLA from a packaged source tree rather than from the Linux kernel tools build system.

## Important APIs/Data Structures
It reads `VERSION` from a local file, appends pkg-config flags for `libtracefs`, defines placeholder target `rtla:`, includes `Makefile.rtla`, and derives `SRC`, `HDR`, and `OBJ` from local `src/*.c` and `src/*.h`. It sets `DOCSRC := Documentation/`.

## Control Flow
After including shared RTLA rules, it builds each C file into an object with default make rules and links `rtla` from `$(OBJ)` plus `$(LIBS)` and `$(EXTLIBS)`. The `clean` target delegates documentation cleanup and removes local binaries, `src/rtla.o`, tarballs, backup files, and objects.

## Dependencies
It depends on a packaged RTLA tree with `VERSION`, `src/`, `Documentation/`, `Makefile.rtla`, a compiler, and pkg-config-provided libtracefs flags. It does not use the kernel tools build system's feature probing.

## Integration Points
`Makefile.rtla`'s tarball target copies this file into the packaged tree as `Makefile`, making it the build entry point for that archive. The linked source set comes from `src/*.c`.

## Risks
The file explicitly warns that this is deprecated. It lacks the main Makefile's feature checks, generated BPF skeleton workflow, and full dependency handling; modern BPF-enabled sources may not build correctly in this path without packaged generated headers or extra libraries.

## Test/Build Signals
Useful signals are `make` in a tarball tree producing `rtla` and printing the deprecation message, and `make clean` removing standalone artifacts. Failures are likely if `VERSION`, documentation, generated headers, or required pkg-config libraries are missing.
