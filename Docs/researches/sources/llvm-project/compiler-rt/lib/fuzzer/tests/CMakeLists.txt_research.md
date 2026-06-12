# Research: sources/llvm-project/compiler-rt/lib/fuzzer/tests/CMakeLists.txt

## Purpose

`tests/CMakeLists.txt` configures libFuzzer unit tests inside compiler-rt. It defines test flags, runtime objects, supported host conditions, libc++/unwinder handling, and generated test targets for libFuzzer and `FuzzedDataProvider`.

## Important APIs and Data Structures

- Test targets: `FuzzerUnitTests` and `FuzzedDataProviderUnitTests`.
- Compile flags: `LIBFUZZER_UNITTEST_CFLAGS`, including compiler-rt/gtest flags, fuzzer include path, `-fno-rtti`, and `-O2`.
- Link flags: `LIBFUZZER_UNITTEST_LINK_FLAGS`, `--driver-mode=g++`, pthread or MSVC defaults, and optional libc++/unwinder flags.
- Runtime target: `RTFuzzerTest.${arch}` built from `RTfuzzer` object libraries.
- `generate_compiler_rt_tests()` creates architecture-specific test binaries.

## Control Flow

CMake includes compiler-rt test helpers, creates aggregate custom targets, adjusts flags for Apple, MSVC, hidden visibility, and Linux libc++ builds, then checks whether the default target architecture is supported. If so, it builds a static fuzzer test runtime and generates the `FuzzerUnittest.cpp` and `FuzzedDataProviderUnittest.cpp` test binaries.

## Dependencies

The file depends on compiler-rt CMake variables, gtest sources, libFuzzer runtime object targets, optional libc++/libc++abi install paths, unwinder detection variables, and `include/fuzzer/FuzzedDataProvider.h`.

## Integration Points

It integrates libFuzzer tests with the broader compiler-rt test infrastructure and runtime build. The test runtime links against the same fuzzer objects built for the host architecture.

## Risks

Linux `-nostdlib++` testing requires a suitable unwinder; missing unwinder configuration causes a fatal CMake error. Host-only testing means unsupported default architectures skip these tests. Flag mismatches with hidden visibility or libc++ builds can cause link failures.

## Test and Build Signals

Signals include CMake generation of `Fuzzer-${arch}-Test` and `FuzzerUtils-${arch}-Test`, successful static runtime creation, correct libc++/unwinder linkage when requested, and test binaries appearing in the configured runtime output directory.
