# Research: sources/llvm-project/flang-rt/cmake/modules/HandleLibs.cmake

## Purpose

`HandleLibs.cmake` selects interface targets representing the C and C++ library headers and runtime libraries used while building Flang-RT. It abstracts whether those dependencies come from the host system or LLVM libc/libc++.

## Important APIs/Data Structures

- Provider variables are `FLANG_RT_LIBC_PROVIDER` and `FLANG_RT_LIBCXX_PROVIDER`.
- Interface targets include `flang-rt-libc-headers`, `flang-rt-libc-static`, `flang-rt-libc-shared`, and `flang-rt-libcxx-headers`.
- Optional compile flags include `-nostdlibinc`, `-nostdlib`, and `-nostdinc++` when probes say they are supported.

## Control Flow

For `system` providers, the file creates empty interface targets. For `llvm` libc, it links headers to `libc-headers`, optionally links static runtimes to `libc` and `libm`, and applies freestanding include/library flags. For `llvm` libc++, it links C++ headers to `cxx-headers` and applies no-stdlib C++ include behavior when supported.

## Dependencies

It depends on validated provider variables from the top-level CMake file, optional LLVM libc/libm/libc++ targets, and compiler flag probe variables.

## Integration Points

`AddFlangRT.cmake` links every runtime library target against these interface targets, making provider selection uniform across static, shared, and object builds.

## Risks

Provider target availability is conditional; missing LLVM libc targets can silently leave interface targets with fewer libraries. The shared LLVM libc path is only a placeholder because LLVM libc lacks shared-library support here.

## Test/Build Signals

A configured build should expose all `flang-rt-libc*` and `flang-rt-libcxx-headers` interface targets. Provider-specific compile options should appear only when the corresponding support probes are true.
