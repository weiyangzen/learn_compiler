# Research: sources/gcc/zlib/amiga/Makefile.sas

## Purpose
`Makefile.sas` is the SAS/C + SMake build script for zlib on classic Amiga systems. It defines how to compile the portable zlib sources into `z.lib`, build example programs, and install headers and the library into Amiga include/library locations.

## Important APIs/data structures
- Toolchain variables define the build interface:
  `CC=sc`, `CFLAGS=OPT`, `LDFLAGS=LIB z.lib`, and the large `SCOPTIONS` macro block containing SAS/C-specific optimization, calling convention, and utility-library flags.
- `OBJS` lists the library object set shared with other zlib builds, covering compression, decompression, checksum, and utility modules.
- `TEST_OBJS` names `example.o` and `minigzip.o`, again as supporting metadata rather than an independently consumed target.
- `SCOPTIONS` is also materialized as a generated file, not just a variable, so the toolchain can consume option text from disk.

## Control flow
- The default `all` target depends on `SCOPTIONS`, `example`, and `minigzip`; generating the options file is part of the standard build path.
- `z.lib` is built by archiving `$(OBJS)` with `oml z.lib r $(OBJS)`.
- `example` and `minigzip` link against `z.lib` using SAS/C's `LINK TO` syntax.
- `install` copies `zlib.h`, `zconf.h`, and `z.lib` into Amiga `INCLUDE:` and `LIB:` destinations.
- `test` mirrors other zlib makefiles by running `example` and a `minigzip` compression/decompression pipeline.
- `SCOPTIONS: Makefile.sas` creates a file containing the `SCOPTIONS` text via an inline here-document style `copy` recipe; `clean` deletes that generated file along with normal build outputs.

## Dependencies
- Requires SAS/C tools such as `sc`, `oml`, `copy`, and Amiga shell commands like `delete`.
- Assumes system destinations `INCLUDE:` and `LIB:` exist and are writable for `install`.
- Depends on the same zlib headers and source modules identified in the explicit dependency footer.

## Integration points
- This file is a platform porting layer for zlib's standard C source set.
- The generated `SCOPTIONS` file integrates with SAS/C's build conventions, making compiler-option persistence part of the build graph.
- The `install` target connects zlib outputs to the Amiga system-wide development environment, unlike `Makefile.pup`, which only builds local artifacts.

## Risks
- Behavior depends heavily on SAS/C and SMake syntax; modern or non-Amiga `make` implementations are unlikely to execute it correctly.
- The generated `SCOPTIONS` file is unusual enough that cleanup or partial rebuild issues could arise if the file gets out of sync with `Makefile.sas`.
- `install` uses direct copy commands into global Amiga locations with no staging prefix, so accidental overwrites are possible.
- Optimization-heavy `SCOPTIONS` can make debugging harder and may expose compiler-specific codegen issues in older toolchains.

## Test/build signals
- Explicit `test` target provides the same lightweight functional smoke test used in other zlib ports.
- `install` target presence is a signal that this Makefile supported actual developer deployment, not only ad hoc local compilation.
- The `clean` target removes `SCOPTIONS`, indicating maintainers considered that generated artifact part of the reproducible build state.
- Bottom-of-file header dependencies document expected compile relationships and support incremental rebuild validation.
