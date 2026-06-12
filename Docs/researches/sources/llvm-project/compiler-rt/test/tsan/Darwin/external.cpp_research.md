# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/external.cpp

## Purpose
tests ThreadSanitizer behavior for `external`; lit directives include RUN, CHECK, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `read`, `write`. Local functions/classes: `main(int argc, char *argv[])`. Data structures/globals detected: `MyObject`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<thread>`, `<stdio.h>`, `<stdlib.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 108 lines, 3900 bytes. Directive mix: 21 `RUN`, 1 `CHECK-NOT`, 3 `CHECK`. Representative lines: `RUN: basename %t-lib-instrumented.dylib | tr -d '\n' > %t.basename`; `RUN: %clangxx_tsan %p/external-lib.cpp -shared \`; `RUN: -o %t-lib-instrumented.dylib \`; `RUN: -install_name @rpath/%{readfile:%t.basename}`; `RUN: basename %t-lib-noninstrumented.dylib | tr -d '\n' > %t.basename`; `RUN: %clangxx_tsan %p/external-lib.cpp -shared -fno-sanitize=thread \`; `RUN: -o %t-lib-noninstrumented.dylib \`; `RUN: -install_name @rpath/%{readfile:%t.basename}`.
