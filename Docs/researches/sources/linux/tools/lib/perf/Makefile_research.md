# Research: sources/linux/tools/lib/perf/Makefile

## Purpose
Builds, tests, installs, and packages the `libperf` static and shared libraries from the Linux tools tree.

## Important APIs/Data Structures
Key variables include `LIBPERF_VERSION`, `LIBPERF_SO`, `LIBPERF_A`, `LIBPERF_IN`, `LIBPERF_PC`, `LIBAPI`, `HDRS`, and `INTERNAL_HDRS`. Targets include `all`, `libs`, `clean`, `make-tests`, `tests`, `install_lib`, `install_headers`, `install_pkgconfig`, `install_doc`, and `install`.

## Control Flow
The makefile derives `srctree`, includes common tools build and architecture makefiles, sets include paths and hidden-visibility PIC CFLAGS, builds `libapi.a`, builds `libperf-in.o`, archives `libperf.a`, links `libperf.so` with a version script, generates pkg-config metadata, builds static and shared test binaries, and installs libraries plus public/internal headers.

## Dependencies
Depends on tools build infrastructure, `tools/lib/api`, compiler/linker variables, `libperf.map`, `libperf.pc.template`, and documentation make targets.

## Integration Points
This is the entry point for standalone libperf builds and installation from the tools subtree.

## Risks
`srctree` derivation assumes directory depth. Hidden visibility requires exported APIs to use `LIBPERF_API`. `-Werror` makes warning drift build-breaking. Install paths rely on prefix/libdir quoting.

## Test/Build Signals
Primary signals are `make libs`, `make tests`, shared-library symlink creation, pkg-config generation, and successful header installation for both public and internal include sets.
