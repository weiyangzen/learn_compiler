# Research: sources/llvm-project/compiler-rt/lib/fuzzer/build.sh

## Purpose

`build.sh` is a simple standalone script for building a static `libFuzzer.a` archive from the libFuzzer `.cpp` files in this directory.

## Important APIs and Data Structures

- `LIBFUZZER_SRC_DIR=$(dirname $0)` locates the source directory.
- `CXX="${CXX:-clang}"` selects the compiler, defaulting to `clang`.
- Each `*.cpp` is compiled with `-g -O2 -fno-omit-frame-pointer -std=c++17`.
- `ar r libFuzzer.a Fuzzer*.o` creates the archive.

## Control Flow

The script launches compilation of each `.cpp` in the libFuzzer directory in the background, waits for all compiles to complete, removes any existing archive, archives `Fuzzer*.o`, and deletes the temporary object files.

## Dependencies

It depends on a POSIX shell, `clang` or a compatible C++ compiler in `CXX`, `ar`, and the local libFuzzer source files.

## Integration Points

This is an alternate lightweight build path outside the main LLVM CMake build. It produces an archive that can be linked with fuzz targets in standalone workflows.

## Risks

The script compiles every top-level `.cpp` but not subdirectory sources such as AFL or dataflow helpers. Background compilation can obscure which file failed unless shell output is inspected. It removes `Fuzzer*.o` in the current directory, so it should be run in a controlled build location.

## Test and Build Signals

Signals include all compile jobs completing, `libFuzzer.a` being produced, no stale `Fuzzer*.o` files remaining, and a fuzz target successfully linking against the archive.
