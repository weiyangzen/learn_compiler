# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/fork_threaded.c

## Purpose
This file is a sanitizer_common test/configuration unit for `fork threaded`. Its own leading comment states: The test uses pthread barriers which are not available on Darwin. FIXME: It probably hangs on this platform. FIXME: False stack overflow report FIXME: Requires `FutexWait` implementation. See __asan::InstallAtForkHandler.

## Important APIs/Data Structures
The file includes `<assert.h>`, `<pthread.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<unistd.h>`, `"sanitizer_common/sanitizer_specific.h"`; defines macros `NOSAN`; defines functions `ShouldNotDeadlock`, `inparent`, `inchild`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `ShouldNotDeadlock`, `inparent`, `inchild` shaping setup or callbacks. The primary lit command is `%clang -O0 %s -o %t && %env_tool_opts=die_after_fork=0 %run %t`

## Dependencies
header dependencies: `<assert.h>`, `<pthread.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<unistd.h>`, `"sanitizer_common/sanitizer_specific.h"`; unsupported on `darwin`, `ppc`, `android && asan`, `target={{.*solaris.*}}`, `target={{.*netbsd.*}}`, `target={{.*apple.*}}`, and 1 more.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clang -O0 %s -o %t && %env_tool_opts=die_after_fork=0 %run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clang -O0 %s -o %t && %env_tool_opts=die_after_fork=0 %run %t` UNSUPPORTED: darwin, ppc, android && asan, target={{.*solaris.*}}, target={{.*netbsd.*}}
