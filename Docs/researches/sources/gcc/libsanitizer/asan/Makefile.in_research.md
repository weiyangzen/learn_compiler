# Research: sources/gcc/libsanitizer/asan/Makefile.in

## Purpose
This automake-generated file defines how the ASan runtime library in `libsanitizer/asan` is compiled, linked, installed, and cleaned within the GCC build. For the listed source set, it is the authoritative build-time inventory showing which translation units become `libasan.la` and which external sanitizer components are linked in.

## Important APIs/Data Structures
`asan_files` is the main source inventory and includes the listed `.cpp` files plus platform-specific units and `asan_interceptors_vfork.S`. `libasan_la_SOURCES`, `libasan_la_LIBADD`, and `libasan_la_LDFLAGS` describe the produced library, its dependent sanitizer libraries, and its versioned link flags. `toolexeclib_LTLIBRARIES` and `nodist_toolexeclib_HEADERS` govern installation of `libasan.la` and `libasan_preinit.o`.

## Control Flow
Configuration expands automake variables, then normal `make` targets compile each entry in `asan_files` into libtool objects, link them into `libasan.la`, and install the library and generated header artifact into `toolexeclibdir`. Clean, mostlyclean, and distclean targets remove built libraries, libtool products, and generated dependency state.

## Dependencies
The file pulls in common include paths through `AM_CPPFLAGS`, global C++ policy through `AM_CXXFLAGS`, and links against `sanitizer_common`, `lsan`, optional interception support, and optional `libbacktrace`. It also depends on top-level configure substitutions such as `EXTRA_CXXFLAGS`, libtool version data, and platform feature toggles like Darwin rpath and mac interposition handling.

## Integration Points
Every listed ASan source file is integrated here by membership in `asan_files`, so adding or removing runtime behavior requires matching build-list changes. The installation of `libasan_preinit.o` is relevant to startup sequencing, and the link dependencies show that allocator, leak-sanitizer, interception, and symbolization pieces are expected to cooperate in the final runtime.

## Risks
Because this is generated automake output, direct edits are fragile and may be overwritten by regenerating from `Makefile.am`. Missing a source entry here would silently exclude a runtime unit from `libasan.la`, while incorrect platform substitutions could change startup or interception behavior without touching C++ code.

## Test/Build Signals
The strongest build signal is the explicit `libasan_la_SOURCES = $(asan_files)` assignment that includes the listed research files. There are no file-local tests in this makefile; `check` delegates to generic `check-am`, so runtime validation is expected to come from higher-level libsanitizer or GCC test suites rather than bespoke ASan make targets here.
