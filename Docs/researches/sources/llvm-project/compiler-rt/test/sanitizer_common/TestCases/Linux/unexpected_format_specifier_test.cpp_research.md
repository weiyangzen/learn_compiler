# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/unexpected_format_specifier_test.cpp

## Purpose
This source is a Linux-specific sanitizer_common regression test for `unexpected format specifier test`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file includes `<stdio.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clang -w -O0 %s -o %t && %run %t 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<stdio.h>`; unsupported on `hwasan`, `lsan`, `msan`, `ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clang -w -O0 %s -o %t && %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: unexpected format specifier in printf interceptor: %Q (reported once per process)`, `CHECK-NOT: unexpected format specifier in printf interceptor`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clang -w -O0 %s -o %t && %run %t 2>&1 | FileCheck %s` CHECK directives: 2; sample `CHECK: unexpected format specifier in printf interceptor: %Q (reported once per process)` UNSUPPORTED: hwasan, lsan, msan, ubsan
