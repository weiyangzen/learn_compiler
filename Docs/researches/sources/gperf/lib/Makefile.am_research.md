# Research: sources/gperf/lib/Makefile.am

## Purpose
`lib/Makefile.am` is the automake source for the gperf support library build. It describes how the private `libgp.a` archive is assembled, primarily from gnulib material and the local hash implementation.

## Important APIs/Data Structures
The central outputs are `noinst_LIBRARIES = libgp.a` and `libgp_a_SOURCES += hash.h hash.cc`.
`include Makefile.gnulib` pulls in the generated gnulib source list and make rules.
`AUTOMAKE_OPTIONS`, `BUILT_SOURCES`, `EXTRA_DIST`, `MOSTLYCLEANFILES`, and `MOSTLYCLEANDIRS` control packaging and cleanup behavior.

## Control Flow
Automake consumes this file to generate `Makefile.in`. The resulting build first compiles gnulib-provided sources and `hash.cc`, then archives them into `libgp.a`. There is no custom recipe logic here; the control flow is declarative and delegated to automake and the included `Makefile.gnulib`.

## Dependencies
It depends on automake, on a generated `Makefile.gnulib`, and on the local `hash.h`/`hash.cc` pair. The archive is static and intentionally not installed (`noinst_`).

## Integration Points
`src/Makefile.in` links `../lib/libgp.a` into the final `gperf` executable.
`autogen.sh` and gnulib import logic maintain the included `Makefile.gnulib` and `gnulib-m4` support files referenced here.

## Risks
Because the makefile includes generated gnulib content, stale imports can break this directory even if the local files are unchanged.
The library source list is minimal and manual, so forgetting to add future helper files here would silently omit them from the archive.

## Test/Build Signals
Successful automake generation and successful creation of `libgp.a` are the main signals.
The explicit `EXTRA_DIST += gnulib-m4/gnulib-cache.m4` line is also a packaging signal that gnulib metadata is expected to ship with maintainer builds.
