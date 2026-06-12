# Research: sources/llvm-project/compiler-rt/test/hwasan/CMakeLists.txt

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/CMakeLists.txt` declares HWASan lit test suites, target features, and runtime dependencies.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: file-local declarations and the surrounding compiler-rt test harness. File-local functions or entry points: no C/C++ runtime function entry point; this file is configuration or data. Includes: none beyond the test harness or plain data contents. Macros/data constants: no file-local macros. The most important observable checks are: NOT COMPILER_RT_STANDALONE_BUILD; COMPILER_RT_HAS_LLD AND "lld" IN_LIST LLVM_ENABLE_PROJECTS.

## Control Flow

CMake collects supported HWASan targets, configures lit site files, and registers the HWASan test suites for build/test execution.

## Dependencies

This CMake file depends on HWASan runtime support, compiler-rt target architecture lists, Android/Linux feature variables, and lit configuration helpers.

## Integration Points

It integrates HWASan tests into compiler-rt check targets by configuring per-platform lit site files and declaring suite dependencies.

## Risks

Incorrect feature or architecture filtering can make pointer-tagging tests run on unsupported targets or skip important HWASan coverage.

## Test/Build Signals

Lit/build directives: no inline RUN line; it is exercised through the enclosing lit/CMake suite or by another test file. No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
