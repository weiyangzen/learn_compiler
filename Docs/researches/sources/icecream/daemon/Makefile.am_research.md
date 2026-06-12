# Research: sources/icecream/daemon/Makefile.am

## Purpose
This Automake file defines how the `iceccd` daemon target is built, linked, and installed. It also lists the daemon-local headers that are part of the build but not installed as public interfaces.

## Important APIs/Data Structures
The main declarations are `sbin_PROGRAMS = iceccd`, `iceccd_SOURCES` listing the daemon translation units, `iceccd_LDADD` specifying linkage against `../services/libicecc.la`, `LIB_KINFO`, `LIBCAP_NG_LIBS`, and `LIBARCHIVE_LIBS`, and `AM_CPPFLAGS` for service and libarchive include paths. `noinst_HEADERS` enumerates daemon-private headers such as `environment.h`, `load.h`, and `file_util.h`.

## Control Flow
There is no runtime behavior here. Automake uses these variables to generate build rules, compile the listed sources, and install the final daemon binary under `sbin`.

## Dependencies
This file depends on configure-populated variables from `configure.ac`, especially platform-conditioned library settings and `LIBARCHIVE_CFLAGS`. The declared source list also reveals that environment installation and load reporting are first-class daemon subsystems.

## Integration Points
The files researched here under `daemon/` are linked into `iceccd` through this fragment. Because `environment.cpp` requires libarchive and `load.cpp` may need platform-specific system libraries, this Makefile is the point where those implementation requirements become concrete linker inputs.

## Risks
Link dependency drift is the main risk: if a daemon source begins using new libraries or headers without updating this fragment or `configure.ac`, the daemon can fail to build only on some platforms. The file’s small size means correctness depends heavily on the surrounding configure machinery staying aligned.

## Test/Build Signals
The generated daemon build is the direct signal. Missing `LIBARCHIVE_LIBS`, `LIBCAP_NG_LIBS`, or `LIB_KINFO` substitutions will show up immediately as compile or link failures for `iceccd`.
