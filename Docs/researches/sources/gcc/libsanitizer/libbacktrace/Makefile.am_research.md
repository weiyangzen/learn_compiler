# Research: sources/gcc/libsanitizer/libbacktrace/Makefile.am

## Purpose
This Automake source file builds libsanitizer’s internal `libbacktrace` convenience library. It vendors selected upstream `libbacktrace` and `libiberty` sources and adds a bridge layer so sanitizer runtimes can use them without namespace or libc-dependency issues.

## Important APIs/data structures
- `noinst_LTLIBRARIES = libsanitizer_libbacktrace.la` keeps the library internal.
- `libsanitizer_libbacktrace_la_SOURCES` includes core backtrace sources plus `bridge.cc`.
- `FORMAT_FILES`, `VIEW_FILES`, and `ALLOC_FILES` abstract over alternate backtrace backends chosen by configure.
- `AM_CPPFLAGS`, `AM_CFLAGS`, and `AM_CXXFLAGS` wire include roots and compiler modes for mixed C/C++ compilation.

## Control flow
Build flow is: compile the always-on source set, include configure-selected backend sources through `EXTRA_*_SOURCES`, link the chosen backend objects through `LIBADD`, and emit one internal libtool library used by higher-level sanitizer runtimes.

## Dependencies
Dependencies include upstream `libbacktrace`, `libiberty` demangling code, libtool, autoconf-selected backend variables, and sanitizer headers under the local source tree.

## Integration points
The resulting library is later consumed by runtimes such as LeakSanitizer when `LIBBACKTRACE_SUPPORTED` is enabled. `bridge.cc` is the direct integration piece with sanitizer-common internal string/memory helpers.

## Risks
This build file coordinates mixed-language upstream code and configure-time backend selection, so portability issues can come from either source layout assumptions or mismatched backend variables. Namespace isolation is also critical because the library is linked into runtimes that coexist with application code.

## Test/build signals
The source grouping makes backend selection explicit, and `bridge.cc` indicates deliberate adaptation rather than raw vendoring. Build support for both C and C++ objects is a notable signal because the library combines upstream C with sanitizer-side C++.
