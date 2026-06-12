# Research: sources/llvm-project/lldb/test/API/macosx/lc-note/multiple-binary-corefile/Makefile

## Purpose
This make fragment defines how the `lc-note/multiple-binary-corefile` LLDB API test fixture is built. It selects source files, debug-info policy, compiler/linker extras, and any helper binaries or dylibs needed by the paired Python test.

## Important APIs/Data Structures
- `MAKE_DSYM := NO`
- `C_SOURCES := main.c`
- `LD_EXTRAS := -L. -lone -ltwo`
- `.PHONY: libone.dylib libtwo.dylib`
- `all: libone.dylib libtwo.dylib a.out create-empty-corefile`
- `create-empty-corefile:`
- `libone.dylib: one.c`
- `libtwo.dylib: two.c`

## Control Flow
Make execution starts from `all` or the default rule, establishes fixture-specific variables, optionally builds helper dylibs/tools first, and then delegates common compilation/link/signing behavior to `Makefile.rules`. Recipe commands in this file are:
- `"$(MAKE)" -f "$(MAKEFILE_RULES)" EXE=create-multibin-corefile \`
- `CXX_SOURCES=create-multibin-corefile.cpp`
- `"$(MAKE)" -f $(MAKEFILE_RULES) \`
- `DYLIB_ONLY=YES DYLIB_NAME=one DYLIB_C_SOURCES=one.c`
- `DYLIB_ONLY=YES DYLIB_NAME=two DYLIB_C_SOURCES=two.c`

## Dependencies
- `include Makefile.rules`
- `MAKE_DSYM := NO`
- `C_SOURCES := main.c`
- `LD_EXTRAS := -L. -lone -ltwo`

## Integration Points
This file binds the `lc-note/multiple-binary-corefile` Python test to concrete build artifacts such as `a.out`, helper dylibs, fat binaries, simulator binaries, or core-file creator tools. Variables like `C_SOURCES`, `CXX_SOURCES`, `LD_EXTRAS`, `MAKE_DSYM`, and custom targets are consumed by the shared LLDB test make infrastructure.

## Risks
The recipe is Darwin-toolchain sensitive: `lipo`, `dsymutil`, SDK roots, architecture targets, dylib install names, reexport/alias options, and codesigning behavior can all affect whether the paired test sees the intended Mach-O layout. Typos in phony target names or helper-tool dependencies can silently skip required artifacts.

## Test and Build Signals
A passing build produces the named executable and any helper libraries/tools before the Python test launches LLDB. Build failures, missing dylibs, absent dSYM settings, incorrect architecture slices, or unresolved linker flags are the primary failure signals for this file.
