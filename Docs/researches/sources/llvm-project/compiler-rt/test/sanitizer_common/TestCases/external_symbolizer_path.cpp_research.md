# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/external_symbolizer_path.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `external_symbolizer_path`; lit directives include RUN, UNSUPPORTED, REQUIRES. Source comments indicate: If the binary looks up libraries using an rpath, we can't test this without copying the whole lib dir or polluting the build dir. The above also applies if the binary is built with libc++..

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_symbolize_pc`, `printf`. Local functions/classes: `Symbolize()`, `main()`. Data structures/globals detected: `buffer`.

## Control Flow
Defined entry/helper units include `Symbolize()`, `main()`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
direct includes/imports: `<sanitizer/common_interface_defs.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence; locale/libc formatting differences.

## Test/Build Signals
Source size: 42 lines, 1436 bytes. Directive mix: 1 `REQUIRES`, 3 `UNSUPPORTED`, 13 `RUN`. Representative lines: `REQUIRES: static-libs`; `UNSUPPORTED: libcxx-used`; `RUN: rm -rf %t.bin`; `RUN: mkdir %t.bin`; `RUN: cp $(which llvm-symbolizer) %t.bin`; `RUN: rm -rf %t.dir`; `RUN: mkdir %t.dir`; `RUN: %clangxx -O0 %s -o %t && cd %t.dir`.
