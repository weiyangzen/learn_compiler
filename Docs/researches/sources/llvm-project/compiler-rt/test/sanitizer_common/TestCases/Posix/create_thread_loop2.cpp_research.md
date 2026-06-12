# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/create_thread_loop2.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `create thread loop2`. Its own leading comment states: Simple stress test for of pthread_create. Increase arg to use as benchmark. Crashes on Android. Occasionally hangs on macOS using LSAN.

## Important APIs/Data Structures
The file includes `<cstdint>`, `<pthread.h>`, `<stdlib.h>`; defines functions `null_func`, `loop`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `null_func`, `loop` shaping setup or callbacks. The primary lit command is `%clangxx -O3 -pthread %s -o %t && %run %t 10`

## Dependencies
header dependencies: `<cstdint>`, `<pthread.h>`, `<stdlib.h>`; unsupported on `android`, `darwin && lsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clangxx -O3 -pthread %s -o %t && %run %t 10`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O3 -pthread %s -o %t && %run %t 10` UNSUPPORTED: android, darwin && lsan
