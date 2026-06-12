# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/realpath.cpp

## Purpose
This source is a Posix-specific sanitizer_common regression test for `realpath`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file includes `<limits.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -O0 %s -o %t && %run %t m1 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<limits.h>`, `<stdio.h>`, `<stdlib.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clangxx -O0 %s -o %t && %run %t m1 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: REALPATH /{{.+}}/realpath.cpp`, `CHECK: REALPATH /{{.+}}`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O0 %s -o %t && %run %t m1 2>&1 | FileCheck %s` CHECK directives: 3; sample `CHECK: REALPATH /{{.+}}/realpath.cpp`
