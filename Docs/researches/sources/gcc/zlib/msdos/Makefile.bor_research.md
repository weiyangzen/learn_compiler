# Research: sources/gcc/zlib/msdos/Makefile.bor

## Purpose
This makefile builds zlib and its example executables for Borland C++ or Turbo C++ style DOS toolchains, with explicit support for segmented memory models and small-model tuning.

## Important APIs/Data Structures
- Key variables include `MODEL`, `CPU_TYP`, `CC`, `LD`, `AR`, `CFLAGS`, `LDFLAGS`, and `ZLIB_LIB`.
- Object lists are split into `OBJ1`/`OBJ2` and `OBJP1`/`OBJP2` to keep archive command lines under the DOS 128-byte limit.
- Targets build `zlib_$(MODEL).lib`, `example.exe`, and `minigzip.exe`.

## Control Flow
The default `all` target compiles each `.c` into `.obj`, archives the library in two passes, and then links the example programs. `test` runs the example executable and a simple `minigzip | minigzip -d` pipeline. `clean` removes objects, libraries, executables, backups, and `foo.gz`.

## Dependencies
- Borland/Turbo compiler tools `bcc`, `tlib`, and compatible linker behavior.
- Source dependencies explicitly list the zlib core plus example/test sources under `test/`.
- Optional user flags can be injected through `LOCAL_ZLIB`.

## Integration Points
This file integrates the zlib sources into a legacy DOS build workflow and codifies which internal files are needed for gzip and inflate support on that toolchain.

## Risks
- Memory-model configuration is fragile; the file warns that small-model builds require reduced `MAX_WBITS` and `MAX_MEM_LEVEL`.
- Hard-coded DOS command behavior like `-del` and archive command splitting assumes specific tool semantics.
- The example targets reference `test/example.c` and `test/minigzip.c`, which may differ from source-tree layouts in other forks.

## Test/Build Signals
- The comments document exact invocation and memory-limit tuning guidance.
- Presence of `infback`, `inflate`, `inffast`, and `inftrees` in the object lists confirms this build includes the full inflate stack.
