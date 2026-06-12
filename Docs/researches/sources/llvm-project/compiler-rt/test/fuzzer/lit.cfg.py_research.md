# Research: sources/llvm-project/compiler-rt/test/fuzzer/lit.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/fuzzer/lit.cfg.py` configures the libFuzzer lit test suite: shell mode, features, compiler substitutions, sanitizer options, and run environment.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: file-local declarations and the surrounding compiler-rt test harness. File-local functions or entry points: no C/C++ runtime function entry point; this file is configuration or data. Includes: none beyond the test harness or plain data contents. Macros/data constants: no file-local macros. The most important observable checks are: successful completion, expected crash behavior, or surrounding lit assertions provide the observable signal..

## Control Flow

lit imports the file during suite discovery, computes platform features, builds compiler command substitutions, and stores environment overrides before individual `.test` files run.

## Dependencies

This configuration depends on Python lit, compiler-rt CMake-provided `config` fields, Clang paths, target flags, sanitizer runtimes, and platform feature detection.

## Integration Points

It integrates with LLVM lit by defining suffixes, shell execution mode, available features, substitutions such as `%cpp_compiler`, and sanitizer environment variables.

## Risks

Misconfigured substitutions or feature gates can silently skip tests, compile them with the wrong sanitizer set, or make platform-specific failures look like target regressions.

## Test/Build Signals

Lit/build directives: no inline RUN line; it is exercised through the enclosing lit/CMake suite or by another test file. No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
