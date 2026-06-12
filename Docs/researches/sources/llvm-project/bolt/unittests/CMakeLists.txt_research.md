# Research: sources/llvm-project/bolt/unittests/CMakeLists.txt

## Purpose
This CMake file defines the umbrella BOLT unit-test target and adds the unit-test subdirectories.

## Important APIs/data structures
It creates custom target `BoltUnitTests`, assigns it to folder `BOLT/Tests`, defines helper function `add_bolt_unittest`, and adds `Core`, `Profile`, and `Passes`.

## Control flow
CMake creates the target, defines the helper wrapper around `add_unittest`, then descends into the three subdirectories.

## Dependencies
It depends on LLVM's `add_unittest` CMake infrastructure and child test directories.

## Integration points
This is the entry point for compiling BOLT's gtest-based unit tests.

## Risks
Subdirectory omissions remove whole test suites from the build. The helper is intentionally small, so policy or target-name changes must happen in child files or LLVM CMake.

## Test/build signals
The `BoltUnitTests` target should exist and aggregate Core, Profile, and Passes test targets.
