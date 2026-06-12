# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/pthread_join.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `pthread join`. Its own leading comment states: FIXME: Crashes on some bots in pthread_exit.

## Important APIs/Data Structures
The file includes `<assert.h>`, `<ctime>`, `<errno.h>`, `<pthread.h>`, `<stdint.h>`, `<stdlib.h>`, `<unistd.h>`; defines functions `fn`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `fn` shaping setup or callbacks. The primary lit command is `%clangxx -pthread %s -o %t`

## Dependencies
header dependencies: `<assert.h>`, `<ctime>`, `<errno.h>`, `<pthread.h>`, `<stdint.h>`, `<stdlib.h>`, `<unistd.h>`; requires `glibc`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -pthread %s -o %t`, `%env_tool_opts=detect_invalid_join=false %run %t 0`, `%env_tool_opts=detect_invalid_join=false %run %t %if tsan %{ 0 %} %else %{ 1 %}`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx -pthread %s -o %t` REQUIRES: glibc
