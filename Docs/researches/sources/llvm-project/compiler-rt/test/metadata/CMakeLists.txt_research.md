# Research: sources/llvm-project/compiler-rt/test/metadata/CMakeLists.txt

## Purpose

`sources/llvm-project/compiler-rt/test/metadata/CMakeLists.txt` wires the sanitizer metadata test directory into the compiler-rt test build. It declares test suites or dependencies so lit can discover and execute the sanitizer regression tests.

## Important APIs and Data Structures

Functions/entry points: `list`, `get_test_cc_for_arch`, `endif`.

CMake commands used: `if`, `set`, `list`, `get_test_cc_for_arch`, `configure_lit_site_cfg`, `add_lit_testsuite`, `endif`.

## Control Flow

CMake evaluates this file while configuring compiler-rt tests. It declares the test suite metadata and dependencies, then defers actual execution to lit-generated targets and substitutions.

## Dependencies

Dependencies are limited to the compiler-rt lit environment and standard language/runtime support visible from the source.

## Integration Points

Integrated by CMake into compiler-rt test targets, which then invoke lit over this suite. Connects to sanitizer coverage metadata callbacks and instrumentation emitted by the compiler.

## Risks

Changing target names or dependencies can break lit target generation even when individual tests still compile.

## Test and Build Signals

Build/test signal is successful inclusion or compilation in the surrounding compiler-rt lit/CMake suite; no standalone `RUN` line is visible in this file.
