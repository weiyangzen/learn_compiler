# Research: sources/linux/tools/thermal/lib/Makefile

## Purpose
This Makefile builds and installs `libthermal_tools`, the small support library used by thermal tools. It produces static and shared libraries plus a pkg-config file and install targets.

## Important APIs/Data Structures
Important variables include `LIBTHERMAL_TOOLS_VERSION`, `OUTPUT`, `srctree`, `CFLAGS`, `INCLUDES`, `LIBTHERMAL_TOOLS_SO`, `LIBTHERMAL_TOOLS_A`, `LIBTHERMAL_TOOLS_IN`, and `LIBTHERMAL_TOOLS_PC`. Important targets are `libs`, `all`, `clean`, `install_lib`, `install_headers`, `install_pkgconfig`, and `install`.

## Control Flow
The build includes kernel tools Makefile helpers, compiles the `libthermal_tools` object through the tools build system, archives it into `.a`, links it into `.so`, creates soname symlinks, and generates pkg-config metadata from a template. Install copies libraries, headers, and pkg-config files under `DESTDIR`/`prefix`.

## Dependencies
It depends on `tools/scripts/Makefile.include`, `tools/scripts/Makefile.arch`, `tools/build/Makefile.include`, libnl include paths, kernel tools headers, and the local `libthermal_tools` build description.

## Integration Points
Thermal command-line tools link with `-lthermal_tools` and include headers from this directory. The install targets expose `include/thermal.h` and pkg-config metadata for external consumers.

## Risks
The file contains `CFGLAS` assignments that appear intended as `LDFLAGS`, so link flag propagation may be fragile. `-Werror` can break builds on warning drift. `srctree` inference assumes the directory remains under the kernel tools hierarchy.

## Test/Build Signals
Successful `make` produces `libthermal_tools.a`, `libthermal_tools.so.<version>`, symlinks, and `libthermal_tools.pc`. Successful install populates lib, header, and pkg-config paths.
