# Research: sources/linux/tools/lib/symbol/Makefile

## Purpose
Builds and installs the static `libsymbol.a` library and `symbol` public headers.

## Important APIs/Data Structures
Defines `LIBFILE`, `SYMBOL_IN`, compiler/archive tools, `CFLAGS`, install directories, `HDRS`, and targets for build, install, and clean.

## Control Flow
Derives `srctree`, includes shared tools make fragments, configures warning/optimization flags, builds `libsymbol-in.o` through the tools build system, archives it into `libsymbol.a`, and installs headers under `include/symbol`.

## Dependencies
Includes `../../scripts/Makefile.include`, `../../scripts/utilities.mak`, and `$(srctree)/tools/build/Makefile.include`. Uses `CC`, `AR`, `LD`, `RM`, and `install`.

## Integration Points
Used by Linux tools needing kallsyms parsing and symbol helpers.

## Risks
`WERROR` can turn environment/compiler warning differences into build failures. Install path quoting and clean behavior mirror other tools libraries and can be sensitive to unusual paths.

## Test/Build Signals
`make -C tools/lib/symbol` should create `libsymbol.a`; install targets should place headers under `$(prefix)/include/symbol`.
