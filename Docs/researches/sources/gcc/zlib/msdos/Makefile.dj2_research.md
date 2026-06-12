# Research: sources/gcc/zlib/msdos/Makefile.dj2

## Purpose
This makefile builds and optionally installs zlib for the DJGPP v2 DOS GCC environment, using GNU-style archive rules and dependency files.

## Important APIs/Data Structures
- It defines `CC=gcc`, warning-heavy `CFLAGS`, `AR=ar rcs`, `LIBS=libz.a`, and `LDLIBS=-L. -lz`.
- `OBJS` includes the full compression, gzip, and inflate implementation set.
- Installation uses `INCLUDE_PATH` and `LIBRARY_PATH`, usually sourced from `djgpp.env`.

## Control Flow
Pattern rules build `.o` files and then archive them into `libz.a`. Executable targets link `example.exe` and `minigzip.exe` against the freshly built library. `install` copies headers and the archive into DJGPP include/library directories, `uninstall` removes them, and `clean` also removes generated dependency `.d` files.

## Dependencies
- A DJGPP GCC environment with `gcc`, `ar`, DOS-compatible copy/delete tools, and optionally `djgpp.env` configuration.
- Header and library install paths depend on external environment variables.
- Optional `OBJA` allows an assembly object such as `match.o` to be included.

## Integration Points
This file integrates zlib into the DJGPP packaging and installation layout rather than only building local binaries. It is also one of the few listed files that exercises installation semantics in addition to compilation.

## Risks
- The makefile assumes DOS command variants like `copy /Y` and `del`, so running it in a mismatched shell environment can fail.
- Install behavior depends on correctly configured `INCLUDE_PATH` and `LIBRARY_PATH`; wrong values can silently copy files to unintended locations.
- The linked test commands assume the example programs build and are runnable in the current DOS environment.

## Test/Build Signals
- `test` and `check` run both example executables, which is stronger validation than a library-only build.
- Auto-included `.d` files show this makefile expects compiler-generated dependency tracking.
