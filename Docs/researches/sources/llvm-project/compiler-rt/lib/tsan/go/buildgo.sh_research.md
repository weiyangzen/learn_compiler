# Research: sources/llvm-project/compiler-rt/lib/tsan/go/buildgo.sh

## Purpose
Builds and smoke-tests the Go ThreadSanitizer runtime object for the detected or requested GOOS/GOARCH.

## Important APIs/Data Structures
Important variables are `HOST_GOOS`, `HOST_GOARCH`, `GOOS`, `GOARCH`, `SRCS`, `OSCFLAGS`, `ARCHCFLAGS`, `OSLDFLAGS`, and output `race_${GOOS}_${GOARCH}.syso`.

## Control Flow
The script detects host platform, constructs a concatenated `gotsan.cpp` from TSan and sanitizer_common sources with `#line` markers, compiles debug and optimized objects, links `test.c`, checks for unintended libc references when required, and runs the smoke test unless skipped.

## Dependencies
Depends on shell tools, `uname`, optional `lscpu`, a C/C++ compiler, `nm`, platform libraries, and the listed TSan/sanitizer source paths.

## Integration Points
Used by TSan CMake `GotsanRuntimeCheck` and by Go runtime integration to produce the `.syso` race runtime object.

## Risks
Platform detection is string-based and defaults can be empty on unknown hosts. Concatenating sources assumes include paths and macro definitions match Go runtime constraints. Some BSD builds still depend on libc.

## Test/Build Signals
Build/test signals are `race_* .syso`, linked `test`, no unwanted `__libc_` symbols where prohibited, and successful execution with `GORACE=exitcode=0 atexit_sleep_ms=0`.
