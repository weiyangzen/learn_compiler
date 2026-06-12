# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/external-ignore-noninstrumented.cpp

## Purpose
tests ThreadSanitizer behavior for `external-ignore-noninstrumented`; lit directives include RUN, CHECK-NOT, CHECK.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`. Local functions/classes: `main(int argc, char *argv[])`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 21 lines, 758 bytes. Directive mix: 8 `RUN`, 1 `CHECK-NOT`, 1 `CHECK`. Representative lines: `RUN: basename %t-lib.dylib | tr -d '\n' > %t.basename`; `RUN: %clangxx_tsan -shared %p/external-lib.cpp -fno-sanitize=thread -DUSE_TSAN_CALLBACKS \`; `RUN: -o %t-lib.dylib -install_name @rpath/%{readfile:%t.basename}`; `RUN: basename %t-module.dylib | tr -d '\n' > %t.basename`; `RUN: %clangxx_tsan -shared %p/external-noninstrumented-module.cpp %t-lib.dylib -fno-sanitize=thread \`; `RUN: -o %t-module.dylib -install_name @rpath/%{readfile:%t.basename}`; `RUN: %clangxx_tsan %s %t-module.dylib -o %t`; `RUN: %run %t 2>&1 | FileCheck %s`.
