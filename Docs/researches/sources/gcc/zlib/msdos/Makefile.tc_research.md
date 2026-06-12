# Research: sources/gcc/zlib/msdos/Makefile.tc

## Purpose
This makefile targets Turbo C 2.01 and Turbo C++ 1.01 for DOS, building zlib plus example programs with memory-model awareness similar to the Borland variant.

## Important APIs/Data Structures
- Core variables include `MODEL`, `CC=tcc`, `LD=tcc`, `AR=tlib`, `CFLAGS`, `LDFLAGS`, and `ZLIB_LIB`.
- `OBJ1/OBJ2` and `OBJP1/OBJP2` again split archive creation to stay within DOS command-length limits.
- The commented alternate `CFLAGS` line documents how to lower memory usage by reducing `MAX_WBITS` and `MAX_MEM_LEVEL`.

## Control Flow
The `all` target builds the library and two example executables. Compilation uses a simple suffix rule from `.c` to `.obj`, the library is assembled in two passes, and `test` runs a minimal example plus gzip pipeline before `clean` removes generated files.

## Dependencies
- Turbo C/Turbo C++ command-line tools and DOS shell commands.
- The standard zlib source set plus example/test sources.
- Build-time memory tuning is controlled directly in `CFLAGS`.

## Integration Points
This file is effectively the Turbo-compiler sibling of the Borland/MSC makefiles, capturing the same source integration strategy for yet another legacy DOS toolchain.

## Risks
- The comments warn that small-model support is only viable with reduced window and memory settings.
- Tool invocation and archive semantics are highly specific to Turbo tools and unlikely to work unmodified in modern shells.

## Test/Build Signals
- The makefile embeds clear memory-usage guidance and a round-trip smoke test.
- The object lists confirm that even this legacy build includes `infback`, `inffast`, `inflate`, and `inftrees`.
