# Research: sources/icecream/scheduler/Makefile.am

## Purpose
This Automake fragment defines how the Icecream scheduler executable is built and which scheduler-private headers are distributed in the build.

## Important APIs/Data Structures
- `sbin_PROGRAMS = icecc-scheduler`: installs the scheduler binary into the system sbin set.
- `icecc_scheduler_SOURCES = compileserver.cpp job.cpp jobstat.cpp scheduler.cpp`: the full scheduler compilation unit list in this directory.
- `icecc_scheduler_LDADD = ../services/libicecc.la`: links against the shared internal services library.
- `noinst_HEADERS`: exposes `compileserver.h`, `job.h`, `jobstat.h`, and `scheduler.h` to the build without installing them.
- `AM_LIBTOOLFLAGS = --silent`: keeps libtool quieter during builds.

## Control Flow
1. Automake reads this file while generating `Makefile.in`.
2. The scheduler target is compiled from the four listed `.cpp` files.
3. Link resolution pulls in `libicecc.la` from `sources/icecream/services`.
4. Header declarations remain internal to the build tree because they are marked `noinst_HEADERS`.

## Dependencies
- Depends on Automake/libtool conventions.
- Requires `../services/libicecc.la` to be built successfully first or as part of the same recursive build.

## Integration Points
- Connects the scheduler implementation files to the shared communications/logging/job library in `services`.
- Encodes the scheduler’s directory-level boundary: only `scheduler.cpp`, `compileserver.cpp`, `job.cpp`, and `jobstat.cpp` become part of the executable.

## Risks
- Missing a new source file here would compile successfully only until unresolved symbols appear at link time or functionality silently disappears.
- The internal headers are not installed, which is correct for this layout, but it means any external consumer must go through the binary or shared services library rather than scheduler internals.

## Test/Build Signals
- This file is the authoritative build signal for the scheduler target in this subset.
- A successful `make` or `ninja` of `icecc-scheduler` validates that the listed sources and `libicecc.la` still fit together.
