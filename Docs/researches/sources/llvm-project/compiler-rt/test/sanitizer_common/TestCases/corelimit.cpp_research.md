# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/corelimit.cpp

## Purpose
checks sanitizer common runtime behavior for `corelimit`; lit directives include RUN, UNSUPPORTED. Source comments indicate: rlim_cur will be set to zero or one depending on the target OS and initial core limits. See comments in DisableCoreDumperIfNecessary()..

## Important APIs/Data Structures
Targeted APIs/symbols: `getrlimit`. Local functions/classes: `main()`. Data structures/globals detected: `rlimit`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<sys/time.h>`, `<sys/resource.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 18 lines, 454 bytes. Directive mix: 1 `RUN`, 1 `UNSUPPORTED`. Representative lines: `RUN: %clangxx -O0 %s -o %t && %run %t`; `UNSUPPORTED: lsan,ubsan`.
