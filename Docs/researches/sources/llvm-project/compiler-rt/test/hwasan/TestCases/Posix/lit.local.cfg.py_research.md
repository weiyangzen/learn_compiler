# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/lit.local.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/lit.local.cfg.py` applies local HWASan lit configuration for this platform-specific test directory.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: file-local declarations and the surrounding compiler-rt test harness. File-local functions or entry points: no C/C++ runtime function entry point; this file is configuration or data. Includes: none beyond the test harness or plain data contents. Macros/data constants: no file-local macros. The most important observable checks are: successful completion, expected crash behavior, or surrounding lit assertions provide the observable signal..

## Control Flow

lit loads the file after the parent suite config and applies directory-local constraints before discovering test cases.

## Dependencies

This local lit config depends on parent HWASan lit configuration and platform feature variables.

## Integration Points

It integrates a Linux or POSIX subdirectory with HWASan lit discovery by adding local feature gates, substitutions, or unsupported markers.

## Risks

A wrong local gate can run platform-only tests where required kernel, allocator, or pointer-tagging behavior is unavailable.

## Test/Build Signals

Lit/build directives: no inline RUN line; it is exercised through the enclosing lit/CMake suite or by another test file. No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
