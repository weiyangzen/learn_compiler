# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/readlinkat.c

## Purpose
This source is a Posix-specific sanitizer_common regression test for `readlinkat`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file includes `<assert.h>`, `<fcntl.h>`, `<limits.h>`, `<stdio.h>`, `<string.h>`, `<unistd.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clang -O0 %s -o %t && %run %t`

## Dependencies
header dependencies: `<assert.h>`, `<fcntl.h>`, `<limits.h>`, `<stdio.h>`, `<string.h>`, `<unistd.h>`; expected failures for `i386-netbsd && asan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clang -O0 %s -o %t && %run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clang -O0 %s -o %t && %run %t` XFAIL: i386-netbsd && asan
