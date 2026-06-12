# Research: sources/llvm-project/compiler-rt/test/gwp_asan/lit.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/gwp_asan/lit.cfg.py` configures the GWP-ASan lit test suite, compiler substitutions, Scudo/GWP-ASan options, and platform support.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: file-local declarations and the surrounding compiler-rt test harness. File-local functions or entry points: no C/C++ runtime function entry point; this file is configuration or data. Includes: none beyond the test harness or plain data contents. Macros/data constants: no file-local macros. The most important observable checks are: successful completion, expected crash behavior, or surrounding lit assertions provide the observable signal..

## Control Flow

lit loads the file, builds compiler/linker substitutions around Scudo and GWP-ASan, sets environment defaults, and marks non-Linux targets unsupported.

## Dependencies

This lit configuration depends on compiler-rt CMake config fields, Clang, Scudo standalone archives, GWP-ASan runtime libraries, and Linux platform support.

## Integration Points

It integrates GWP-ASan tests with lit by defining `%clang_gwp_asan`, `%clangxx_gwp_asan`, `%env_scudo_options=`, suffixes, and default `SCUDO_OPTIONS` that enable sampling every allocation.

## Risks

Incorrect Scudo link flags or sampling options can make guarded-allocation tests pass without actually using GWP-ASan, or fail due to missing online symbolization support.

## Test/Build Signals

Lit/build directives: no inline RUN line; it is exercised through the enclosing lit/CMake suite or by another test file. No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
