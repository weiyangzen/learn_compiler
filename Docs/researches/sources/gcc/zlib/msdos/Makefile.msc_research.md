# Research: sources/gcc/zlib/msdos/Makefile.msc

## Purpose
This makefile builds zlib for Microsoft C 5.1+ DOS environments, with explicit CPU and memory-model selection and separate library/application compiler flags.

## Important APIs/Data Structures
- Key variables are `MODEL`, `CPU_TYP`, `CC=cl`, `LD=link`, `CFLAGS`, `LIB_CFLAGS`, `LDFLAGS`, and `ZLIB_LIB=zlib_$(MODEL).lib`.
- Library objects are split into `OBJ1` and `OBJ2` to satisfy DOS command-length limits when invoking `lib`.
- Example objects are built with `CFLAGS` rather than `LIB_CFLAGS` so the application code is not forced to use `-Zl`.

## Control Flow
The build compiles library objects, archives them in two `lib` invocations, and then links `example.exe` and `minigzip.exe` with Microsoft `link`. `test` runs the example and a gzip round-trip pipeline; `clean` removes build outputs, maps, backups, and temporary gzip files.

## Dependencies
- Microsoft DOS compiler and linker tools with support for segmented memory flags like `-A`, `-G`, and `/farcall/packcode`.
- The zlib core sources and `test/example.c` / `test/minigzip.c` example sources.
- Optional user overrides via `LOCAL_ZLIB`.

## Integration Points
This file codifies how zlib is packaged for older Microsoft DOS compilers and shows the full set of objects needed to expose gzip and inflate functionality in that environment.

## Risks
- The comments call out known compiler issues such as `-Ox` generating bad code on MSC 5.1.
- Segmented-model and far-call options are toolchain-specific and easy to misconfigure.
- Like the Borland file, it assumes command-length workarounds and legacy DOS shell behavior.

## Test/Build Signals
- The makefile explicitly documents supported compiler versions and invocation style.
- Inclusion of runtime smoke tests and special-case flags for example objects are strong build-health signals.
