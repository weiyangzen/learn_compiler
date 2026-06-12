# Research: sources/gcc/libsanitizer/hwasan/Makefile.am

## Purpose
`Makefile.am` is the authoritative Automake source for building `libhwasan.la`. It declares the HWASan runtime source set, compile flags, link dependencies, install targets, and the special preinit object handling needed for very-early runtime startup.

## Important APIs/Data Structures
The key build variables are `hwasan_files`, `libhwasan_la_SOURCES`, `libhwasan_la_LIBADD`, `libhwasan_la_LDFLAGS`, `DEFS`, and `toolexeclib_LTLIBRARIES`. `nodist_toolexeclib_HEADERS = libhwasan_preinit.o` exposes the preinit object as an install artifact rather than a normal public header.

## Control Flow
The file first defines include paths and hard-coded compilation behavior, notably `-DHWASAN_WITH_INTERCEPTORS=1`, `-fno-exceptions`, `-fno-rtti`, and `-std=gnu++17`. It then enumerates the runtime sources, links against `sanitizer_common`, `lsan`, optional `interception`, and optional `libbacktrace`, and finally installs `libhwasan.la` with version metadata from `libtool-version`. A small copy rule duplicates `hwasan_preinit.o` into `libhwasan_preinit.o`.

## Dependencies
It depends on the generated substitutions from `configure.ac` such as `link_libhwasan`, `LIBBACKTRACE_SUPPORTED`, `USING_MAC_INTERPOSE`, `ENABLE_DARWIN_AT_RPATH`, `EXTRA_CXXFLAGS`, and GCC version helpers.

## Integration Points
This file is the build-level join point for the runtime sources listed in the work item. The `hwasan_preinit.cpp` object is surfaced here, `hwasan_interceptors.cpp` is compiled only because interceptors are enabled in `DEFS`, and downstream GCC/libtool installation uses `toolexeclibdir`.

## Risks
Build behavior can diverge from source expectations if `DEFS` and source conditionals stop matching. The source list is manually curated, so adding new runtime files without updating this file leaves code out of the library. The copied preinit object is also easy to overlook because it is not part of a normal header install path.

## Test/Build Signals
The clearest signals are the `hwasan_files` manifest, `libhwasan_la_LIBADD` entries, and the explicit `-DHWASAN_WITH_INTERCEPTORS=1` compile define. A successful Automake regeneration should yield a `Makefile.in` with the same source list and link graph.
