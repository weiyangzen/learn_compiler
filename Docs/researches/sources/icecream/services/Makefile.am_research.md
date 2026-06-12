# Research: sources/icecream/services/Makefile.am

## Purpose
This Automake file defines the shared `libicecc` library build, its installed public headers, its internal headers, and the generated `icecc.pc` pkg-config metadata installation path.

## Important APIs/Data Structures
- Library target:
  - `lib_LTLIBRARIES = libicecc.la`
  - `libicecc_la_SOURCES = job.cpp comm.cpp exitcode.cpp getifaddrs.cpp logging.cpp ncpus.c pipes.cpp tempfile.c platform.cpp gcc.cpp util.cpp`
- Link dependencies:
  - `$(LZO_LDADD)`
  - `$(LIBZSTD_LIBS)`
  - `$(LIBCAP_NG_LIBS)`
  - `$(DL_LDADD)`
- PIC flags:
  - `libicecc_la_CFLAGS`
  - `libicecc_la_CXXFLAGS`
- Installed headers:
  - `job.h`
  - `comm.h`
  - `logging.h`
- Internal headers:
  - `exitcode.h`, `getifaddrs.h`, `ncpus.h`, `pipes.h`, `tempfile.h`, `platform.h`, `util.h`
- Pkg-config install variables:
  - `pkgconfigdir`
  - `pkgconfig_DATA = icecc.pc`

## Control Flow
1. Automake uses this file to generate build rules for `libicecc.la`.
2. The listed service sources compile into a shared convenience library used by both daemon and scheduler targets.
3. Public headers are installed under `$(includedir)/icecc`, while support-only headers remain internal to the build.
4. The generated `icecc.pc` file is installed under the platform pkg-config directory.

## Dependencies
- Depends on Automake and libtool.
- Pulls in optional compression, capability, and dynamic-loading libraries through configure-substituted variables.

## Integration Points
- `scheduler/Makefile.am` links `icecc-scheduler` against this library.
- The daemon sources also include many of these headers and depend on the compiled service implementations.
- The pkg-config installation path connects build-time metadata to downstream consumers of `libicecc`.

## Risks
- Source-list drift here would break either daemon or scheduler linkage in ways that can be subtle until a rarely used helper is referenced.
- The installed public header set is intentionally small; adding a service API without updating this file would leave downstream consumers unable to compile against it.
- Optional library variables from configure must stay aligned with actual source usage.

## Test/Build Signals
- This file is the primary build signal for the shared Icecream support library in the listed subset.
- Successful linking of both `iceccd` and `icecc-scheduler` is indirect evidence that `libicecc.la` still exports the needed functionality.
- Installing `icecc.pc` correctly is a packaging signal for consumers outside the immediate project tree.
