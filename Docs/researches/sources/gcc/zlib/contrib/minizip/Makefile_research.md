# Research: sources/gcc/zlib/contrib/minizip/Makefile

## Purpose
- This makefile is the simple hand-written build entry point for the MiniZip demo programs in non-Autotools environments.
- It focuses on compiling `miniunz` and `minizip` against `../../libz.a` rather than building the full library packaging described elsewhere.

## Important APIs/Data Structures
- The important targets are `all`, `miniunz`, `minizip`, `test`, and `clean`.
- The object group variables `UNZ_OBJS` and `ZIP_OBJS` define how the CLI programs consume `unzip.o`, `ioapi.o`, `minizip.o`, and the parent zlib static library.

## Control Flow
- Compilation is driven by a generic `.c.o` rule that honors `CC` and appends `-O -I../..` to `CFLAGS`.
- The `all` target builds both CLI tools, while the `test` target creates a small archive, lists it, extracts it, compares the recovered file, and cleans temporary artifacts.

## Dependencies
- The build depends on a prebuilt `../../libz.a`, the demo source files, and a POSIX-like shell with utilities such as `rm`, `mv`, `echo`, and `cmp`.
- It does not manage platform-specific sources such as `iowin32.c`, so the makefile is oriented toward the plain stdio-based path.

## Integration Points
- This file integrates MiniZip only as a pair of executables, not as an installable library; users link against the parent zlib archive directly.
- The include path `-I../..` ties the demos to the in-tree zlib headers instead of treating MiniZip as an external package.

## Risks
- The makefile is intentionally minimal and does not cover optional features such as BZip2, Windows I/O back-ends, or library installation.
- Because the `test` target exercises only a tiny happy path, it is a smoke test rather than strong compatibility coverage.

## Test/Build Signals
- The `test` target is the clearest verification signal: it round-trips a small text file through `minizip` and `miniunz` and then compares bytes with `cmp`.
- Build behavior is controlled through standard `make` variables `CC` and `CFLAGS`, which makes the file useful as a lightweight portability check.
