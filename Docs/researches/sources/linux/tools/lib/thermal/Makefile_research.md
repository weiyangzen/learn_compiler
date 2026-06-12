# Research: sources/linux/tools/lib/thermal/Makefile

## Purpose
Builds, installs, and packages `libthermal` as both static and shared libraries plus headers and pkg-config metadata.

## Important APIs/Data Structures
Defines version components, `LIBTHERMAL_SO`, `LIBTHERMAL_A`, `LIBTHERMAL_IN`, `LIBTHERMAL_PC`, `THERMAL_UAPI`, include paths, and install targets.

## Control Flow
Derives `srctree`, includes tools make fragments, gathers libnl CFLAGS, symlinks the thermal UAPI header into tools, builds `libthermal-in.o`, archives and links libraries, creates soname symlinks, generates `libthermal.pc`, and installs library/header/pkgconfig files.

## Dependencies
Requires tools build infrastructure, `pkg-config`/libnl headers, thermal UAPI header, `libthermal.map`, and `libthermal.pc.template`.

## Integration Points
Produces the library consumed by thermal tools and external users including `<thermal.h>`.

## Risks
The file appends linker flags to `CFGLAS`, likely a typo for `CFLAGS`/`LDFLAGS`, so those flags may be ignored. `-Werror` is always appended. Shared-link command depends on version script availability.

## Test/Build Signals
`make -C tools/lib/thermal` should produce `libthermal.a`, `libthermal.so.0.0.1`, symlinks, and `libthermal.pc`; install targets should stage headers and pkg-config metadata.
