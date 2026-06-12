# Research: sources/gcc/libobjc/Makefile.in

## Purpose
Generated makefile for building and installing the GNU Objective-C runtime library and its optional GC variant.

## Important APIs/Data Structures
Defines source lists (`OBJC_SOURCE_FILES`, `C_SOURCE_FILES`), object lists (`OBJS`, `OBJS_GC`), compile/link recipes using libtool, install targets for libraries and headers, and recursive multilib variables like `MULTIDO`.

## Control Flow
`all` builds `libobjc$(libsuffix).la` and optional GC output, source-specific compile rules produce `.lo` objects, `runtime-info.h` is generated for `sendmsg.c`, and install targets copy libraries plus public headers into GCC versioned directories.

## Dependencies
Depends on configure substitutions, libtool, GCC build-tree headers, optional Boehm GC flags, and multilib infrastructure.

## Integration Points
Drives compilation of `class.c` and the rest of libobjc. Header installation exposes the runtime API to Objective-C consumers.

## Risks
As generated build logic, drift from `configure`/`aclocal` inputs can cause confusing breakage. Paths are tightly coupled to GCC's multi-lib install layout.

## Test/Build Signals
Primary signal is successful production and installation of `libobjc`/`libobjc_gc`. There is no active `check` logic in this file.
