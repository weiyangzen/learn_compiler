# Research: sources/gcc/libsanitizer/tsan/Makefile.am

## Purpose
Defines the Automake source of truth for building the ThreadSanitizer runtime library within `libsanitizer/tsan`.

## Important APIs/Data Structures
- Build variables: `AM_CPPFLAGS`, `DEFS`, `AM_CXXFLAGS`, `AM_CCASFLAGS`.
- Library targets: `toolexeclib_LTLIBRARIES = libtsan.la`, `nodist_toolexeclib_HEADERS = libtsan_preinit.o`.
- Source lists: `tsan_files`, `libtsan_la_SOURCES`, `EXTRA_libtsan_la_SOURCES`.
- Link dependencies: `libtsan_la_LIBADD`, `libtsan_la_DEPENDENCIES`, optional `LIBBACKTRACE_SUPPORTED` additions.
- Packaging/install helpers: `libtsan_la_LDFLAGS`, `AM_MAKEFLAGS`.

## Control Flow
Automake consumes this file to generate `Makefile.in`. The build collects the listed TSan sources into `libtsan.la`, adds target-dependent assembly objects, links against `sanitizer_common` and `interception`, conditionally includes `libbacktrace`, and copies `tsan_preinit.o` to the installed `libtsan_preinit.o` artifact.

## Dependencies
Depends on the surrounding autotools environment, top-level GCC/libsanitizer configuration substitutions, libtool, and optional backtrace support.

## Integration Points
This file is the build-time integration point between the TSan runtime sources and the broader GCC/libsanitizer build. Adding or removing TSan implementation files here directly changes what ships in `libtsan.la`.

## Risks
Source-list drift is the main risk: if implementation files or target assembly objects are missing here, code may compile locally elsewhere but not ship in the runtime. Flag choices also encode ABI and runtime assumptions such as `-fno-exceptions`, hidden visibility, and C++17 mode.

## Test/Build Signals
Primary signals are successful `automake` regeneration and `libtsan.la` builds across supported targets. The explicit source list also reveals that this work item covers only a subset of a larger TSan runtime build graph.
