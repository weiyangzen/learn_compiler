# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/odd_stack_size.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `odd stack size`. Its own leading comment states: Fail on powerpc64 bots with: AddressSanitizer: CHECK failed: asan_thread.cpp:315 "((AddrIsInStack((uptr)&local))) != (0)" https://lab.llvm.org/buildbot/#/builders/18/builds/8162 Occasionally fail on loongarch64 machine

## Important APIs/Data Structures
The file includes `<assert.h>`, `<stdlib.h>`, `<sys/resource.h>`, `<sys/wait.h>`, `<unistd.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -O1 %s -o %t && %run %t`

## Dependencies
header dependencies: `<assert.h>`, `<stdlib.h>`, `<sys/resource.h>`, `<sys/wait.h>`, `<unistd.h>`; requires `page-size-4096`; unsupported on `android`, `target=powerpc64{{.*}}`, `target=loongarch64{{.*}}`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -O1 %s -o %t && %run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O1 %s -o %t && %run %t` REQUIRES: page-size-4096 UNSUPPORTED: android, target=powerpc64{{.*}}, target=loongarch64{{.*}}
