# Research: sources/gcc/zlib/contrib/minizip/Makefile.am

## Purpose
- This Automake file defines how MiniZip is packaged as a libtool library and optional demo executables in Autotools-based builds.
- It is the canonical build description for installations that want headers, `pkg-config` metadata, and a reusable `libminizip.la`.

## Important APIs/Data Structures
- The core targets are `libminizip.la`, `miniunzip`, and `minizip`, with the demo programs guarded by the `COND_DEMOS` conditional.
- Important variables include `AM_CPPFLAGS`, `AM_LDFLAGS`, `libminizip_la_SOURCES`, `minizip_include_HEADERS`, and `pkgconfig_DATA`.
- The `WIN32` conditional injects `iowin32.c` and `iowin32.h` into the build, making platform-specific I/O support part of the packaging layer.

## Control Flow
- The file first declares the library, then conditionally enables the two demo binaries when `--enable-demos` is active.
- It computes parent zlib include and library directories from the top-level Autotools tree, assembles the library source list, and installs headers plus `minizip.pc` metadata.

## Dependencies
- It depends on Automake and Libtool conventions and assumes the parent zlib tree is located two directories above both source and build roots.
- The library sources reference `zip.c` even though that file is outside this work item, which is the clearest sign that this build recipe packages the full zip/unzip library rather than just the listed files.

## Integration Points
- This file is the bridge between MiniZip's source set and distribution tooling: it determines what gets installed, what becomes public headers, and which demos link against the library.
- Its `WIN32` conditional is the integration point for the Windows HANDLE-based file back-end from `iowin32.c`.

## Risks
- The path assumptions to the parent zlib tree are fragile if MiniZip is vendored or rearranged independently.
- Because the demos are optional and the library is versioned through Libtool metadata, packaging mistakes can show up as install-time or link-time problems rather than compile failures.

## Test/Build Signals
- The main build signals are the `COND_DEMOS` and `WIN32` Automake conditionals and the `-version-info 1:0:0` libtool versioning line.
- A successful `make check` is not declared here, so the practical verification surface is whether the library and optional binaries link cleanly in the generated Autotools build.
