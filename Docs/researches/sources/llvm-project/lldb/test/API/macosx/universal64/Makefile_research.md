# Research: sources/llvm-project/lldb/test/API/macosx/universal64/Makefile

## Purpose
This make fragment defines how the `universal64` LLDB API test fixture is built. It selects source files, debug-info policy, compiler/linker extras, and any helper binaries or dylibs needed by the paired Python test.

## Important APIs/Data Structures
- `EXE := fat.out`
- `all: fat.out`
- `fat.out: fat.x86_64h.out fat.x86_64.out`
- `fat.x86_64.out: fat.x86_64.o`
- `fat.x86_64h.out: fat.x86_64h.o`
- `fat.x86_64.o: main.c`
- `fat.x86_64h.o: main.c`

## Control Flow
Make execution starts from `all` or the default rule, establishes fixture-specific variables, optionally builds helper dylibs/tools first, and then delegates common compilation/link/signing behavior to `Makefile.rules`. Recipe commands in this file are:
- `DSFLAGS_EXTRAS=-fat64`
- `lipo -fat64 -create -o $@ $^`
- `$(CC) -isysroot $(SDKROOT) -target x86_64-apple-macosx10.9 -o $@ $<`
- `$(CC) -isysroot $(SDKROOT) -target x86_64h-apple-macosx10.9 -o $@ $<`
- `$(CC) -isysroot $(SDKROOT) -g -O0 -target x86_64-apple-macosx10.9 -c -o $@ $<`
- `$(CC) -isysroot $(SDKROOT) -g -O0 -target x86_64h-apple-macosx10.9 -c -o $@ $<`

## Dependencies
- `include Makefile.rules`
- `EXE := fat.out`

## Integration Points
This file binds the `universal64` Python test to concrete build artifacts such as `a.out`, helper dylibs, fat binaries, simulator binaries, or core-file creator tools. Variables like `C_SOURCES`, `CXX_SOURCES`, `LD_EXTRAS`, `MAKE_DSYM`, and custom targets are consumed by the shared LLDB test make infrastructure.

## Risks
The recipe is Darwin-toolchain sensitive: `lipo`, `dsymutil`, SDK roots, architecture targets, dylib install names, reexport/alias options, and codesigning behavior can all affect whether the paired test sees the intended Mach-O layout. Typos in phony target names or helper-tool dependencies can silently skip required artifacts.

## Test and Build Signals
A passing build produces the named executable and any helper libraries/tools before the Python test launches LLDB. Build failures, missing dylibs, absent dSYM settings, incorrect architecture slices, or unresolved linker flags are the primary failure signals for this file.
