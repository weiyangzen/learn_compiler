# Research: sources/gcc/zlib/msdos/Makefile.emx

## Purpose
This makefile targets the EMX/GCC environment, building zlib as `zlib.a` plus the example executables with GNU-style rules but DOS-oriented file commands.

## Important APIs/Data Structures
- It defines `CC=gcc`, warning-oriented `CFLAGS`, `LIBS=zlib.a`, and `LDLIBS=-L. -lzlib`.
- `OBJS` again includes the full gzip and inflate implementation set, including `infback.o`, `inffast.o`, and `inftrees.o`.
- Pattern rules manage both object compilation and executable linking.

## Control Flow
The default `all` target builds `example.exe` and `minigzip.exe`, implicitly requiring the archive target when needed. `test` runs the sample executable and a `minigzip` compression/decompression pipeline. `clean` removes dependency files, objects, executables, the archive, and `foo.gz`.

## Dependencies
- An EMX-compatible GCC/ar toolchain plus DOS-style copy/delete utilities.
- The example sources and all listed zlib core sources must be present in the expected working directory.

## Integration Points
This makefile integrates zlib into the EMX environment, differing from the DJGPP variant mainly in archive naming and link flags rather than source composition.

## Risks
- Like the other DOS makefiles, it mixes GNU make features with DOS shell commands, so the surrounding build environment must match those assumptions.
- It lacks an install target, so consumers must manage artifact placement themselves.

## Test/Build Signals
- `test` provides a simple runtime smoke check through the example utilities.
- Included `.d` dependency handling signals expected GCC support for `-MMD`.
