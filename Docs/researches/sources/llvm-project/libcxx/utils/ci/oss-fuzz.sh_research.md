# Research: sources/llvm-project/libcxx/utils/ci/oss-fuzz.sh

## Purpose
Builds libc++ fuzzing test binaries for OSS-Fuzz.

## Important APIs/Data Structures
SANITIZER handling, BUILD/INSTALL/MONOREPO_ROOT variables, loop over libcxx/test/libcxx/fuzzing/*.pass.cpp.

## Control Flow
The script optionally augments undefined sanitizer flags for unsigned overflow trapping, installs libc++ headers through runtimes CMake, then compiles each fuzzing .pass.cpp with C++20, LIBCPP_OSS_FUZZ, libc++ include path, pthread/dl, and LIB_FUZZING_ENGINE into OUT.

## Dependencies
Depends on OSS-Fuzz environment variables CXX/CXXFLAGS/OUT/LIB_FUZZING_ENGINE/SANITIZER, cmake, and libc++ fuzzing sources.

## Integration Points
Used by OSS-Fuzz continuous fuzzing builds for libc++.

## Risks
Only headers are installed, so fuzzers link against the environment’s runtime choices. Shell variable assumptions can fail outside OSS-Fuzz.

## Test/Build Signals
Signals are produced fuzzer executables in OUT and compiler/linker failures.
