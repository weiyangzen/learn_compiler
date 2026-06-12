# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/pthread_getaffinity_np.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `pthread getaffinity np`. Its own leading comment states: Android does not implement pthread_getaffinity_np. (Note: libresolv is integrated with libc, but apparently only sched_getaffinity).

## Important APIs/Data Structures
The file includes `<assert.h>`, `<pthread.h>`, `<sys/sysinfo.h>`, `<sanitizer/msan_interface.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -O0 %s -o %t && %run %t`

## Dependencies
header dependencies: `<assert.h>`, `<pthread.h>`, `<sys/sysinfo.h>`, `<sanitizer/msan_interface.h>`; unsupported on `android`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -O0 %s -o %t && %run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O0 %s -o %t && %run %t` UNSUPPORTED: android
