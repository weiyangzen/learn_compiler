# Research: sources/llvm-project/lldb/test/API/macosx/indirect_symbol/Makefile

## Purpose
This make fragment defines how the `indirect_symbol` LLDB API test fixture is built. It selects source files, debug-info policy, compiler/linker extras, and any helper binaries or dylibs needed by the paired Python test.

## Important APIs/Data Structures
- `C_SOURCES := main.c`
- `LD_EXTRAS := -L. -lindirect -lreexport`
- `.PHONY: build-libindirect build-libreepxoprt`
- `all: build-libindirect build-libreepxoprt a.out`
- `build-libindirect: indirect.c`
- `build-libreepxoprt: reexport.c`

## Control Flow
Make execution starts from `all` or the default rule, establishes fixture-specific variables, optionally builds helper dylibs/tools first, and then delegates common compilation/link/signing behavior to `Makefile.rules`. Recipe commands in this file are:
- `"$(MAKE)" -f $(MAKEFILE_RULES) \`
- `DYLIB_C_SOURCES=indirect.c DYLIB_NAME=indirect DYLIB_ONLY=YES \`
- `LD_EXTRAS="-Wl,-image_base,0x200000000"`
- `DYLIB_C_SOURCES=reexport.c DYLIB_NAME=reexport DYLIB_ONLY=YES \`
- `LD_EXTRAS="-L. -lindirect -Wl,-alias_list,$(SRCDIR)/alias.list"`

## Dependencies
- `include Makefile.rules`
- `C_SOURCES := main.c`
- `LD_EXTRAS := -L. -lindirect -lreexport`

## Integration Points
This file binds the `indirect_symbol` Python test to concrete build artifacts such as `a.out`, helper dylibs, fat binaries, simulator binaries, or core-file creator tools. Variables like `C_SOURCES`, `CXX_SOURCES`, `LD_EXTRAS`, `MAKE_DSYM`, and custom targets are consumed by the shared LLDB test make infrastructure.

## Risks
The recipe is Darwin-toolchain sensitive: `lipo`, `dsymutil`, SDK roots, architecture targets, dylib install names, reexport/alias options, and codesigning behavior can all affect whether the paired test sees the intended Mach-O layout. Typos in phony target names or helper-tool dependencies can silently skip required artifacts.

## Test and Build Signals
A passing build produces the named executable and any helper libraries/tools before the Python test launches LLDB. Build failures, missing dylibs, absent dSYM settings, incorrect architecture slices, or unresolved linker flags are the primary failure signals for this file.
