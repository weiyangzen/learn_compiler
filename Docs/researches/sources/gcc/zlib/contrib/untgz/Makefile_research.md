# Research: sources/gcc/zlib/contrib/untgz/Makefile

## Purpose
Defines a Unix-like build recipe for `untgz`, a small utility that lists or extracts files from gzip-compressed tar archives using zlib.

## Important APIs/data structures
- Targets: `untgz`, `untgz.o`, `../../libz.a`, and `clean`.
- Compiler settings: `CC=cc`, `CFLAGS=-g`.
- Link step explicitly uses `-L../.. -lz`.

## Control flow
- Building `untgz` depends on compiling `untgz.c` with the zlib root include path and linking against `../../libz.a`.
- If the static zlib library is absent, the Makefile descends to the zlib root, runs `./configure`, and then `make`.
- `clean` removes the binary, object file, and editor backup files.

## Dependencies
- Requires a Unix-like shell, a C compiler, and the zlib root build system.
- Depends on `untgz.c` and `../../zlib.h`.
- Assumes the zlib root supports `./configure` and `make`, which is typical for autotools-style Unix builds.

## Integration points
- Builds the CLI implementation in `untgz.c` against the main zlib library.
- Serves as the Unix counterpart to `Makefile.msc` for Windows builds.
- Demonstrates `gz*` API consumption from a contrib utility rather than from the core library itself.

## Risks
- Hardcodes a static-library prerequisite and an in-tree recursive build, which is convenient but not ideal for package-managed or out-of-tree builds.
- Uses `-lz` while also depending on `../../libz.a`; platform linker behavior may vary depending on search paths and local installations.
- No test target is provided, so successful compilation is the only automated signal.

## Test/build signals
- Build signal is straightforward: compile `untgz.c` and link it with the zlib library.
- The recursive `../../libz.a` target shows intended tight coupling with the zlib source tree.
- Lack of tests means runtime behavior must be validated manually by invoking the resulting utility.
