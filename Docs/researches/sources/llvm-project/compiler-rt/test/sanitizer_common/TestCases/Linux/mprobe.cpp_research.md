# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/mprobe.cpp

## Purpose
This source is a Linux-specific sanitizer_common regression test for `mprobe`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`, `<mcheck.h>`; defines macros `MCHECK_OK`; defines functions `check_heap`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `check_heap` shaping setup or callbacks. The primary lit command is `%clangxx %s -o %t && %run %t 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`, `<mcheck.h>`; unsupported on `android, hwasan, ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx %s -o %t && %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: Success!`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx %s -o %t && %run %t 2>&1 | FileCheck %s` CHECK directives: 2; sample `CHECK: Success!` UNSUPPORTED: android, hwasan, ubsan
