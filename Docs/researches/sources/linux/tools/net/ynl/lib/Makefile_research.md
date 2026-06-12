# Research: sources/linux/tools/net/ynl/lib/Makefile

## Purpose
This Makefile builds the core YNL C support library object used by the top-level `libynl.a` archive.

## Important APIs/Data Structures
The source list is centered on `ynl.c` and its corresponding object `ynl.o`. It uses local include paths and common warning/optimization flags consistent with the generated bindings.

## Control Flow
The default target compiles the library object. `clean` removes local object files, and `distclean` extends cleanup as needed for generated or build byproducts in this directory.

## Dependencies
It depends on the host C compiler, YNL library headers in this directory, and kernel/tool include paths configured by the Makefile. The top-level Makefile expects `lib/ynl.o` to exist before archiving `libynl.a`.

## Integration Points
`sources/linux/tools/net/ynl/Makefile` builds this subdirectory before archiving `lib/ynl.o` with generated protocol objects. Generated user bindings include headers from `../lib/`.

## Risks
Any ABI change in `ynl.c`/headers must remain compatible with all generated `*-user.c` files. A clean failure here blocks top-level `libynl.a` even if generated objects build.

## Test/Build Signals
`make -C sources/linux/tools/net/ynl/lib` should produce `ynl.o`; top-level `make -C sources/linux/tools/net/ynl libynl.a` verifies integration with generated objects.
