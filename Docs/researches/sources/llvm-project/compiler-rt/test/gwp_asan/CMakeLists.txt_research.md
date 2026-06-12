# Research: sources/llvm-project/compiler-rt/test/gwp_asan/CMakeLists.txt

## Purpose

`sources/llvm-project/compiler-rt/test/gwp_asan/CMakeLists.txt` wires the GWP-ASan lit suite into compiler-rt testing and enumerates supported architecture configurations.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: file-local declarations and the surrounding compiler-rt test harness. File-local functions or entry points: no C/C++ runtime function entry point; this file is configuration or data. Includes: none beyond the test harness or plain data contents. Macros/data constants: no file-local macros. The most important observable checks are: NOT ANDROID; COMPILER_RT_HAS_SCUDO_STANDALONE.

## Control Flow

CMake expands the supported test configurations, writes lit site configs, and registers the GWP-ASan suite for the build.

## Dependencies

This CMake file depends on compiler-rt GWP-ASan support variables and lit suite configuration helpers.

## Integration Points

It integrates the GWP-ASan directory into compiler-rt check targets by configuring lit site files and runtime dependencies.

## Risks

Wrong dependency wiring can run tests without the needed allocator runtime or omit architectures that should be covered.

## Test/Build Signals

Lit/build directives: no inline RUN line; it is exercised through the enclosing lit/CMake suite or by another test file. No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
