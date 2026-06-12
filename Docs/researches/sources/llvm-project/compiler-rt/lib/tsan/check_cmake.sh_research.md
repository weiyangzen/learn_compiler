# Research: sources/llvm-project/compiler-rt/lib/tsan/check_cmake.sh

## Purpose
Convenience script for configuring, building, and running sanitizer checks from the TSan source directory.

## Important APIs/Data Structures
Uses `ROOT`, an `llvm-build` directory, CMake configuration, and Ninja check targets.

## Control Flow
If `llvm-build` exists it reuses it; otherwise it creates a Release assertions build with Clang and Ninja. It then runs `ninja`, `check-sanitizer`, `check-tsan`, `check-asan`, `check-msan`, and `check-lsan`.

## Dependencies
Depends on bash, Clang, CMake, Ninja, and the LLVM monorepo layout relative to this script.

## Integration Points
Provides a local developer validation path for TSan changes plus neighboring sanitizer suites.

## Risks
It is not hermetic and mutates/uses a build directory inside the source tree. It assumes all requested sanitizer checks are supported on the host.

## Test/Build Signals
Build/test signal is successful completion of all Ninja targets; any command failure stops the script.
