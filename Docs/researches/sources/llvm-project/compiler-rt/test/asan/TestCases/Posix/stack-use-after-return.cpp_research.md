# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/stack-use-after-return.cpp

## Purpose
Regression test for a CHECK failure with small stack size and large frame. Test that we can find UAR in a thread other than main (UAR mode: runtime): Test the max_uar_stack_size_log/min_uar_stack_size_log flag. (uses the previous) Test that we can find UAR in a thread other than main (UAR mode: always):

## Important APIs/Data Structures
Primary local definitions: `Func2`, `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`, `pthread_attr_init`, `fprintf`. Compile-time roles or feature flags: `kSize`, `UseThread`, `kStackSize`, `PTHREAD_STACK_MIN`.

## Control Flow
Conditional compilation switches roles through `kSize`, `UseThread`, `kStackSize`, `PTHREAD_STACK_MIN`. Execution enters `Func2`, `main`. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `stack-use-after-return`.

## Dependencies
C/C++ dependencies include `<limits.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `target=aarch64{{.*}}`, `(arm-linux || armhf-linux) && asan-dynamic-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
18 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-use-after-return`. UNSUPPORTED gates: `target=aarch64{{.*}}`, `(arm-linux || armhf-linux) && asan-dynamic-runtime`. XFAIL markers: `target={{.*(freebsd|netbsd).*}}`.

## Source Evidence
- RUN directives: 18; first directive: `%clangxx_asan  -O0 %s -pthread -o %t && %env_asan_opts=detect_stack_use_after_return=1 not %run %t 2>&1 | FileCheck %s`
- Representative checks: `WRITE of size 1 {{.*}} thread T0`, `#0{{.*}}Func2{{.*}}stack-use-after-return.cpp:[[@LINE-2]]`, `is located in stack of thread T0 at offset`, `'local'{{.*}} <== Memory access at offset {{16|32}} is inside this variable`, `T0: FakeStack created:{{.*}} stack_size_log: 20`
