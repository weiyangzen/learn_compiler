# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/strcasestr.c

## Purpose
checks sanitizer common runtime behavior for `strcasestr`; lit directives include RUN, XFAIL. Source comments indicate: There's no interceptor for strcasestr on Windows.

## Important APIs/Data Structures
Targeted APIs/symbols: `strcasestr`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `s1`, `s2`. Macros/constants: `_GNU_SOURCE`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 16 lines, 343 bytes. Directive mix: 1 `RUN`, 1 `XFAIL`. Representative lines: `RUN: %clang %s -o %t && %run %t 2>&1`; `XFAIL: target={{.*windows-msvc.*}}`.
