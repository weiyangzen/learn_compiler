# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/onprint.cpp

## Purpose
checks sanitizer common runtime behavior for `onprint`; lit directives include RUN, UNSUPPORTED. Source comments indicate: Checks that the __sanitizer_on_print hook gets the exact same sanitizer report as what is printed to stderr..

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_on_print`, `free`, `malloc`, `open`, `write`. Local functions/classes: `main(int argc, char *argv[])`. Data structures/globals detected: `f`, `sink`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for assertion-based validation.

## Dependencies
direct includes/imports: `<cassert>`, `<cstdlib>`, `<fcntl.h>`, `<string.h>`, `<sys/stat.h>`, `<sys/types.h>`, `<unistd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 37 lines, 865 bytes. Directive mix: 3 `RUN`, 1 `UNSUPPORTED`. Representative lines: `RUN: %clangxx %s -o %t`; `RUN: %run %t %t-onprint.txt 2>%t-stderr.txt || true`; `RUN: diff %t-onprint.txt %t-stderr.txt`; `UNSUPPORTED: android`.
